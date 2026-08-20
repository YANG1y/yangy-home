<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { inject } from '@vercel/analytics'
import siteConfig from './config/site.json'
import CommunityIcon from './components/icons/CommunityIcon.vue'
import QqIcon from './components/icons/QqIcon.vue'
import ShopIcon from './components/icons/ShopIcon.vue'
import {
  BarChart3,
  BookOpenText,
  Boxes,
  Braces,
  Calculator,
  Clock3,
  Code2,
  HardDrive,
  Image,
  Mail,
  MessageCircle,
  Moon,
  Send,
  Sun,
} from '@lucide/vue'

const iconMap = {
  BarChart3,
  BookOpenText,
  Boxes,
  Braces,
  Calculator,
  Code2,
  Community: CommunityIcon,
  HardDrive,
  Image,
  Mail,
  MessageCircle,
  QQ: QqIcon,
  Shop: ShopIcon,
  '\u793e\u533a': CommunityIcon,
  '\u5e97\u94fa': ShopIcon,
  Send,
}

const profile = siteConfig.profile
const phrases = siteConfig.typewriterTexts || []

const socialLinks = (siteConfig.socialLinks || []).map((item) => ({
  ...item,
  component: iconMap[item.icon] || Boxes,
}))

const destinations = (siteConfig.destinations || []).map((item) => ({
  ...item,
  component: iconMap[item.icon] || Boxes,
}))

const footerText = siteConfig.footerText || ''
const filingText = siteConfig.filingText || ''
const filingHref = siteConfig.filingHref || ''

const darkMode = ref(false)
const typedText = ref('')
const phraseIndex = ref(0)
const deleting = ref(false)
const elapsedSeconds = ref(0)
const hoveredCard = ref(-1)
let typingTimer
let uptimeTimer

const blockedDocumentEvents = ['contextmenu', 'dragstart', 'selectstart', 'copy', 'cut', 'paste']

const preventPageAction = (event) => {
  event.preventDefault()
  event.stopPropagation()
}

const preventKeyboardShortcuts = (event) => {
  const normalizedKey = event.key.toLowerCase()
  const isRefreshShortcut = event.key === 'F5'
    || (event.ctrlKey && event.shiftKey && normalizedKey === 'r')
    || (event.metaKey && event.shiftKey && normalizedKey === 'r')

  if (isRefreshShortcut) return

  const isFunctionKey = /^F([1-9]|1[0-2])$/.test(event.key)
  const isShortcut = event.ctrlKey || event.metaKey || event.altKey
  const isProtectedKey = ['PrintScreen'].includes(event.key)

  if (isFunctionKey || isShortcut || isProtectedKey) preventPageAction(event)
}

const navigateTo = (target, forceExternal = false) => {
  const href = typeof target === 'string' ? target : target?.href
  const external = forceExternal || (typeof target === 'object' && target?.external)
  if (!href) return

  if (external) {
    window.open(href, '_blank', 'noopener,noreferrer')
    return
  }

  if (href.startsWith('#')) {
    window.location.hash = href.slice(1)
    return
  }

  window.location.assign(href)
}

const uptime = computed(() => {
  const hours = String(Math.floor(elapsedSeconds.value / 3600)).padStart(2, '0')
  const minutes = String(Math.floor((elapsedSeconds.value % 3600) / 60)).padStart(2, '0')
  const seconds = String(elapsedSeconds.value % 60).padStart(2, '0')
  return `${hours} : ${minutes} : ${seconds}`
})

const typeNext = () => {
  if (!phrases.length) return
  const phrase = phrases[phraseIndex.value]
  if (!deleting.value) {
    typedText.value = phrase.slice(0, typedText.value.length + 1)
    if (typedText.value === phrase) {
      deleting.value = true
      typingTimer = window.setTimeout(typeNext, 1700)
      return
    }
  } else {
    typedText.value = phrase.slice(0, Math.max(0, typedText.value.length - 1))
    if (!typedText.value) {
      deleting.value = false
      phraseIndex.value = (phraseIndex.value + 1) % phrases.length
    }
  }
  typingTimer = window.setTimeout(typeNext, deleting.value ? 38 : 86)
}

onMounted(() => {
  inject()
  document.title = siteConfig.pageTitle || document.title
  const favicon = document.querySelector('link[rel="icon"]')
  if (favicon && siteConfig.favicon) favicon.href = siteConfig.favicon
  window.addEventListener('keydown', preventKeyboardShortcuts, true)
  blockedDocumentEvents.forEach((eventName) => {
    document.addEventListener(eventName, preventPageAction, true)
  })
  typeNext()
  uptimeTimer = window.setInterval(() => { elapsedSeconds.value += 1 }, 1000)
})

onBeforeUnmount(() => {
  window.clearTimeout(typingTimer)
  window.clearInterval(uptimeTimer)
  window.removeEventListener('keydown', preventKeyboardShortcuts, true)
  blockedDocumentEvents.forEach((eventName) => {
    document.removeEventListener(eventName, preventPageAction, true)
  })
})
</script>

<template>
  <main class="page" :class="{ dark: darkMode }">
    <div class="pattern"></div>
    <div class="soft-glow glow-one"></div>
    <div class="soft-glow glow-two"></div>

    <section class="content">
      <header class="profile appear appear-1">
        <div class="profile-row">
          <div class="avatar-shell">
            <div class="avatar-ring"></div>
            <div class="avatar">
              <img :src="profile.avatar" :alt="`${profile.name} ${profile.alias}`" />
            </div>
            <span class="online-dot"></span>
          </div>

          <div class="hello">
            <h1>{{ profile.name }}<span class="name-separator">の</span><span class="name-highlight">{{ profile.alias }}</span></h1>
            <p v-if="profile.intro" class="profile-intro">{{ profile.intro }}</p>
          </div>
        </div>

        <div class="typing-line">
          <span>{{ typedText }}</span><i></i>
        </div>

        <div class="quick-links">
          <button v-for="item in socialLinks" :key="item.label" type="button" :aria-label="item.label" @click="navigateTo(item)">
            <component :is="item.component" :size="19" />
          </button>
          <button type="button" aria-label="Toggle theme" @click="darkMode = !darkMode">
            <Transition name="theme-icon" mode="out-in">
              <Sun v-if="darkMode" key="sun" :size="19" />
              <Moon v-else key="moon" :size="19" />
            </Transition>
          </button>
        </div>
      </header>

      <section id="projects" class="destinations appear appear-2">
        <button
          v-for="(item, index) in destinations"
          :key="item.label"
          type="button"
          class="destination-card"
          :class="{ active: hoveredCard === index }"
          @click="navigateTo(item, true)"
          @mouseenter="hoveredCard = index"
          @mouseleave="hoveredCard = -1"
        >
          <div class="card-icon"><component :is="item.component" :size="24" /></div>
          <div class="card-copy"><strong>{{ item.label }}</strong></div>
          <span class="card-dot"></span>
        </button>
      </section>
    </section>

    <footer class="footer appear appear-3">
      <div class="uptime"><Clock3 :size="14" /><span>&#20572;&#30041;&#26102;&#38388;</span><strong>{{ uptime }}</strong></div>
      <p>{{ footerText }}</p>
      <button v-if="filingText" type="button" class="filing-text" @click="navigateTo(filingHref, true)">{{ filingText }}</button>
    </footer>
  </main>
</template>
