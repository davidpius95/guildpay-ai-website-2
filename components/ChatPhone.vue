<script setup lang="ts">
// Animated WhatsApp-style chat inside a CSS phone frame. Types out on scroll
// into view, loops, and is GuildPay-branded. Optionally multilingual: pass
// `langs` (each with its own dir + messages) to get a language switcher with
// full RTL mirroring for Arabic. Backward compatible: pass plain `messages`
// for a single-language chat. Reduced-motion safe; prerender safe.
interface Receipt {
  amount: string; status: string; date: string
  recipient: string; account: string; reference: string
}
interface Msg { from: 'me' | 'bot'; text?: string; receipt?: Receipt }
interface Lang { code: string; label: string; flag?: string; dir?: 'ltr' | 'rtl'; messages: Msg[] }

const props = withDefaults(defineProps<{
  contact?: string
  time?: string
  messages?: Msg[]
  langs?: Lang[]
}>(), { contact: 'GuildPay AI', time: '12:47' })

const active = ref(0)
const count = ref(0)
const typing = ref(false)
const body = ref<HTMLElement | null>(null)
let timers: ReturnType<typeof setTimeout>[] = []
let running = false
let reduced = false

const langList = computed<Lang[]>(() =>
  props.langs && props.langs.length ? props.langs : [{ code: 'en', label: 'English', dir: 'ltr', messages: props.messages || [] }])
const activeLang = computed(() => langList.value[active.value] || langList.value[0])
const msgs = computed(() => activeLang.value.messages)
const dir = computed(() => activeLang.value.dir || 'ltr')
const unread = computed(() => (activeLang.value.code === 'ar' ? '٨٩' : '89'))

// Per-language UI chrome (chat labels that live in the component, not the data)
const UI: Record<string, { day: string; recipient: string; account: string; reference: string }> = {
  en: { day: 'TODAY', recipient: 'Recipient', account: 'Account number', reference: 'Reference' },
  ar: { day: 'اليوم', recipient: 'المستلم', account: 'رقم الحساب', reference: 'المرجع' },
  fr: { day: "AUJOURD'HUI", recipient: 'Destinataire', account: 'Numéro de compte', reference: 'Référence' },
}
const ui = computed(() => UI[activeLang.value.code] || UI.en)

const clear = () => { timers.forEach(clearTimeout); timers = [] }
const scrollDown = () => nextTick(() => { if (body.value) body.value.scrollTop = body.value.scrollHeight })

function play() {
  clear()
  count.value = 0
  typing.value = false
  let t = 500
  msgs.value.forEach((m, i) => {
    if (m.from === 'bot') {
      timers.push(setTimeout(() => { typing.value = true; scrollDown() }, t)); t += 950
      timers.push(setTimeout(() => { typing.value = false; count.value = i + 1; scrollDown() }, t)); t += 650
    } else {
      timers.push(setTimeout(() => { count.value = i + 1; scrollDown() }, t)); t += 780
    }
  })
  timers.push(setTimeout(play, t + 2800)) // pause, then loop
}

function setLang(i: number) {
  if (i === active.value) return
  active.value = i
  if (reduced) { count.value = msgs.value.length; return }
  if (running) play() // replay the same flow in the new language
}

onMounted(() => {
  // Open in the visitor's own language when we can detect it (e.g. an Arabic
  // browser opens the chat in Arabic/RTL). Runs once on the client; the
  // prerendered HTML stays English, and a manual chip tap always wins after.
  if (langList.value.length > 1) {
    const prefs = navigator.languages?.length ? navigator.languages : [navigator.language || 'en']
    for (const pref of prefs) {
      const base = pref.toLowerCase().split('-')[0]
      const idx = langList.value.findIndex((l) => l.code === base)
      if (idx >= 0) { active.value = idx; break }
    }
  }
  reduced = !!window.matchMedia?.('(prefers-reduced-motion: reduce)').matches
  if (reduced) { count.value = msgs.value.length; return }
  const io = new IntersectionObserver((entries) => {
    entries.forEach((e) => {
      if (e.isIntersecting) { if (!running) { running = true; play() } }
      else if (running) { running = false; clear() }
    })
  }, { threshold: 0.3 })
  if (body.value) io.observe(body.value)
  const onVis = () => { if (document.hidden && running) { running = false; clear() } }
  document.addEventListener('visibilitychange', onVis)
  onBeforeUnmount(() => { io.disconnect(); clear(); document.removeEventListener('visibilitychange', onVis) })
})
</script>

<template>
  <div class="cp-wrap">
    <div class="cp-phone" role="img" :aria-label="`Animated ${contact} WhatsApp chat`">
      <div class="cp-island" />
      <div class="cp-screen" :dir="dir">
        <div class="cp-status">
          <span class="cp-time">{{ time }}</span>
          <span class="cp-status-icons">
            <svg width="17" height="11" viewBox="0 0 17 11" fill="currentColor"><rect x="0" y="7" width="3" height="4" rx="1"/><rect x="4.5" y="5" width="3" height="6" rx="1"/><rect x="9" y="2.5" width="3" height="8.5" rx="1"/><rect x="13.5" y="0" width="3" height="11" rx="1"/></svg>
            <svg width="16" height="12" viewBox="0 0 16 12" fill="currentColor"><path d="M8 2.6c2.2 0 4.2.85 5.7 2.25l1.2-1.25A10 10 0 0 0 8 .8 10 10 0 0 0 1.1 3.6l1.2 1.25A8.2 8.2 0 0 1 8 2.6Zm0 3.5c1.25 0 2.4.48 3.25 1.28l1.2-1.25A6.7 6.7 0 0 0 8 5.35c-1.7 0-3.25.65-4.45 1.78l1.2 1.25A5 5 0 0 1 8 6.1Zm0 3.4L9.6 8.3A2.4 2.4 0 0 0 8 7.7c-.62 0-1.18.22-1.6.6L8 9.5Z"/></svg>
            <span class="cp-batt"><span class="cp-batt-fill" /></span>
          </span>
        </div>
        <div class="cp-header">
          <svg class="cp-back" width="11" height="18" viewBox="0 0 11 18" fill="none"><path d="M9.5 1.5 2 9l7.5 7.5" stroke="#4CC2FF" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/></svg>
          <span class="cp-unread">{{ unread }}</span>
          <span class="cp-avatar">
            <svg viewBox="0 0 48 48" width="26" height="26">
              <circle cx="24" cy="22.5" r="19.5" fill="none" stroke="#16A34A" stroke-width="3.4"/>
              <path d="M10 37 L4.5 45 L16 39.5 Z" fill="#16A34A"/>
              <rect x="19.5" y="12.8" width="15" height="6.4" rx="1.6" fill="#2DD4BF"/>
              <rect x="12.5" y="16.5" width="24.5" height="18.5" rx="3.4" fill="#1F2A30"/>
              <path d="M24 19.6 L31.2 22.2 V28.4 C31.2 33.2 27.8 36.4 24 38 C20.2 36.4 16.8 33.2 16.8 28.4 V22.2 Z" fill="#12A150" stroke="#fff" stroke-width="1.2" stroke-linejoin="round"/>
              <path d="M24 29 L24 24.4 M24 29 L20.8 25.9 M24 29 L27.2 25.9" stroke="#fff" stroke-width="1.25" stroke-linecap="round"/>
              <circle cx="24" cy="29" r="1.9" fill="#fff"/>
            </svg>
          </span>
          <span class="cp-name">{{ contact }}</span>
          <svg class="cp-call" width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M6.5 3h3l1.5 4-2 1.5a12 12 0 0 0 5 5l1.5-2 4 1.5v3a2 2 0 0 1-2.2 2A17 17 0 0 1 4.5 5.2 2 2 0 0 1 6.5 3Z" stroke="#e9edef" stroke-width="1.6" stroke-linejoin="round"/></svg>
        </div>
        <div class="cp-body" ref="body">
          <div class="cp-day">{{ ui.day }}</div>
          <template v-for="(m, i) in msgs" :key="`${active}-${i}`">
            <transition name="cp-pop">
              <div v-if="i < count" class="cp-row" :class="m.from === 'me' ? 'cp-out' : 'cp-in'">
                <div class="cp-bubble">
                  <div v-if="m.receipt" class="cp-receipt" dir="ltr">
                    <div class="cp-receipt-top">
                      <span class="cp-receipt-amt">{{ m.receipt.amount }}</span>
                      <span class="cp-receipt-badge">{{ m.receipt.status }}</span>
                    </div>
                    <div class="cp-receipt-date">{{ m.receipt.date }}</div>
                    <dl class="cp-receipt-rows">
                      <div><dt>{{ ui.recipient }}</dt><dd>{{ m.receipt.recipient }}</dd></div>
                      <div><dt>{{ ui.account }}</dt><dd>{{ m.receipt.account }}</dd></div>
                      <div><dt>{{ ui.reference }}</dt><dd>{{ m.receipt.reference }}</dd></div>
                    </dl>
                  </div>
                  <span v-if="m.text" class="cp-text">{{ m.text }}</span>
                  <span class="cp-meta">
                    {{ time }}
                    <svg v-if="m.from === 'me'" class="cp-tick" width="16" height="11" viewBox="0 0 16 11" fill="none"><path d="M1 6l3 3 6-7M6 9l1 .5 6-7" stroke="#53BDEB" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/></svg>
                  </span>
                </div>
              </div>
            </transition>
          </template>
          <transition name="cp-pop">
            <div v-if="typing" class="cp-row cp-in">
              <div class="cp-bubble cp-typing"><span /><span /><span /></div>
            </div>
          </transition>
        </div>
        <div class="cp-input">
          <span class="cp-plus">+</span>
          <div class="cp-field"><span class="cp-caret" /></div>
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><rect x="3" y="3" width="18" height="18" rx="5" stroke="#8696a0" stroke-width="1.6"/><circle cx="9" cy="10" r="1.6" fill="#8696a0"/></svg>
          <svg width="19" height="18" viewBox="0 0 24 24" fill="none"><rect x="2.5" y="6" width="19" height="13" rx="3" stroke="#8696a0" stroke-width="1.6"/><circle cx="12" cy="12.5" r="3.3" stroke="#8696a0" stroke-width="1.6"/><path d="M8 6l1.4-2.2h5.2L16 6" stroke="#8696a0" stroke-width="1.6"/></svg>
          <svg width="14" height="18" viewBox="0 0 24 24" fill="none"><rect x="8.5" y="2.5" width="7" height="12" rx="3.5" stroke="#8696a0" stroke-width="1.6"/><path d="M5 11a7 7 0 0 0 14 0M12 18.5V21" stroke="#8696a0" stroke-width="1.6" stroke-linecap="round"/></svg>
        </div>
      </div>
    </div>

    <div v-if="langList.length > 1" class="cp-switch" role="group" aria-label="Chat language">
      <span class="cp-globe" aria-hidden="true">🌐</span>
      <button
        v-for="(l, i) in langList" :key="l.code" type="button"
        class="cp-chip" :class="{ 'is-active': i === active }"
        :aria-pressed="i === active" @click="setLang(i)"
      >
        <span v-if="l.flag" class="cp-flag">{{ l.flag }}</span>{{ l.label }}
      </button>
    </div>
  </div>
</template>

<style scoped>
.cp-wrap { width: 100%; max-width: 300px; margin: 0 auto; }
.cp-phone {
  position: relative;
  width: 100%;
  aspect-ratio: 300 / 620;
  border-radius: 42px;
  background: #0b141a;
  padding: 11px;
  box-shadow: 0 0 0 11px #1c1c1e, 0 0 0 13px #3a3a3c, 0 30px 60px -18px rgba(6, 30, 18, .5);
}
.cp-island {
  position: absolute;
  top: 20px; left: 50%; transform: translateX(-50%);
  width: 92px; height: 26px; background: #000; border-radius: 16px; z-index: 5;
}
.cp-screen {
  position: relative;
  width: 100%; height: 100%;
  border-radius: 32px; overflow: hidden;
  background: #0b141a;
  display: flex; flex-direction: column;
  font-family: -apple-system, "Segoe UI", Roboto, sans-serif;
}
.cp-screen[dir="rtl"] { font-family: "Segoe UI", Tahoma, "Geeza Pro", "Noto Sans Arabic", -apple-system, sans-serif; }
.cp-status {
  display: flex; align-items: center; justify-content: space-between;
  padding: 12px 22px 6px; color: #fff; font-size: 13px; font-weight: 600;
  direction: ltr;
}
.cp-time { letter-spacing: .3px; }
.cp-status-icons { display: inline-flex; align-items: center; gap: 5px; color: #fff; }
.cp-batt { width: 22px; height: 11px; border: 1px solid rgba(255,255,255,.6); border-radius: 3px; padding: 1.5px; position: relative; }
.cp-batt::after { content: ""; position: absolute; right: -3px; top: 3px; width: 2px; height: 5px; background: rgba(255,255,255,.6); border-radius: 0 1px 1px 0; }
.cp-batt-fill { display: block; width: 70%; height: 100%; background: #31d158; border-radius: 1px; }
.cp-header {
  display: flex; align-items: center; gap: 7px;
  padding: 6px 12px 9px; background: #1f2c34; color: #e9edef;
}
.cp-back { flex-shrink: 0; }
[dir="rtl"] .cp-back { transform: scaleX(-1); }
.cp-unread { font-size: 13px; color: #4CC2FF; margin-inline-end: 1px; }
.cp-avatar { width: 30px; height: 30px; border-radius: 50%; background: #fff; display: grid; place-items: center; flex-shrink: 0; }
.cp-name { font-size: 14px; font-weight: 600; flex: 1; }
.cp-call { flex-shrink: 0; }
.cp-body {
  flex: 1; overflow: hidden; padding: 10px 9px 6px;
  display: flex; flex-direction: column; gap: 7px;
  background:
    linear-gradient(rgba(11,20,26,.94), rgba(11,20,26,.94)),
    repeating-linear-gradient(45deg, #12232d 0 12px, #0f1d25 12px 24px);
  scroll-behavior: smooth;
}
.cp-day { align-self: center; font-size: 9px; color: #8696a0; background: #182229; padding: 3px 9px; border-radius: 7px; margin-bottom: 2px; letter-spacing: .5px; }
.cp-row { display: flex; }
.cp-in { justify-content: flex-start; }
.cp-out { justify-content: flex-end; }
.cp-bubble {
  max-width: 82%;
  padding: 6px 8px 4px;
  border-radius: 9px;
  font-size: 12.5px; line-height: 1.35; color: #e9edef;
  position: relative; word-break: break-word;
  box-shadow: 0 1px 0 rgba(0,0,0,.15);
}
.cp-in .cp-bubble { background: #1f2c34; border-start-start-radius: 2px; }
.cp-out .cp-bubble { background: #005c4b; border-start-end-radius: 2px; }
.cp-text { display: inline; }
.cp-meta {
  display: inline-flex; align-items: center; gap: 3px; justify-content: flex-end;
  float: right; margin: 4px 0 0 8px;
  font-size: 9.5px; color: rgba(233,237,239,.55);
  direction: ltr;
}
[dir="rtl"] .cp-meta { float: left; margin: 4px 8px 0 0; }
.cp-tick { margin-bottom: -1px; }
.cp-typing { display: inline-flex; gap: 3px; padding: 9px 10px; }
.cp-typing span { width: 6px; height: 6px; border-radius: 50%; background: #8696a0; animation: cp-bounce 1.2s infinite; }
.cp-typing span:nth-child(2) { animation-delay: .18s; }
.cp-typing span:nth-child(3) { animation-delay: .36s; }
@keyframes cp-bounce { 0%, 60%, 100% { transform: translateY(0); opacity: .5; } 30% { transform: translateY(-4px); opacity: 1; } }
/* in-chat receipt card (kept LTR — account/reference numerals) */
.cp-receipt { width: 190px; background: #eafaf1; border-radius: 8px; overflow: hidden; color: #0a2a1c; margin-bottom: 2px; }
.cp-receipt-top { display: flex; align-items: center; justify-content: space-between; padding: 9px 10px 4px; }
.cp-receipt-amt { font-size: 15px; font-weight: 800; color: #0a0d14; }
.cp-receipt-badge { font-size: 8px; font-weight: 700; color: #fff; background: #16a34a; padding: 2px 6px; border-radius: 10px; text-transform: capitalize; }
.cp-receipt-date { font-size: 8.5px; color: #5b6b62; padding: 0 10px 7px; }
.cp-receipt-rows { display: flex; flex-direction: column; gap: 4px; padding: 8px 10px 10px; margin: 0; border-top: 1px dashed #b9d9c8; }
.cp-receipt-rows > div { display: flex; justify-content: space-between; gap: 8px; }
.cp-receipt-rows dt { font-size: 8.5px; color: #6b7c72; margin: 0; }
.cp-receipt-rows dd { font-size: 8.5px; font-weight: 600; color: #0a2a1c; margin: 0; }
.cp-input {
  display: flex; align-items: center; gap: 9px;
  padding: 8px 12px calc(8px + env(safe-area-inset-bottom));
  background: #0b141a; color: #8696a0;
}
.cp-plus { font-size: 20px; line-height: 1; color: #8696a0; }
.cp-field { flex: 1; height: 30px; background: #1f2c34; border-radius: 16px; display: flex; align-items: center; padding: 0 12px; }
.cp-caret { width: 1.5px; height: 15px; background: #16a34a; animation: cp-blink 1s steps(1) infinite; }
@keyframes cp-blink { 50% { opacity: 0; } }
.cp-pop-enter-active { transition: transform .25s cubic-bezier(.2,.8,.3,1.2), opacity .25s ease; }
.cp-pop-enter-from { transform: translateY(7px) scale(.96); opacity: 0; }
/* language switcher */
.cp-switch { position: relative; z-index: 5; display: flex; align-items: center; justify-content: center; gap: 6px; flex-wrap: wrap; margin-top: 16px; }
.cp-globe { font-size: 13px; opacity: .7; margin-inline-end: 2px; }
.cp-chip {
  display: inline-flex; align-items: center; gap: 5px;
  padding: 6px 12px; border-radius: 999px;
  border: 1.5px solid #e3e8ef; background: #fff;
  font: inherit; font-size: 12.5px; font-weight: 600; color: #364152;
  cursor: pointer; transition: transform .16s, box-shadow .16s, background-color .16s, border-color .16s, color .16s;
}
.cp-chip.is-active { background: #16A34A; border-color: #16A34A; color: #fff; box-shadow: 0 8px 18px -8px rgba(22,163,74,.55); }
.cp-chip:not(.is-active):hover { transform: translateY(-2px); box-shadow: 0 8px 16px -10px rgba(10,45,28,.25); }
.cp-flag { font-size: 14px; }
@media (prefers-reduced-motion: reduce) {
  .cp-pop-enter-active { transition: none; }
  .cp-typing span, .cp-caret { animation: none; }
  .cp-chip { transition: none; }
}
</style>
