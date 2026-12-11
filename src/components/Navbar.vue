<template>
  <header class="topbar">
    <router-link to="/" class="brand" aria-label="Portfolio home" @click="closeMenu">
      <span class="brand-mark">RP</span>
      <span class="brand-name">Raúl Pérez Portolés<span class="brand-cursor">_</span></span>
    </router-link>

    <nav class="desktop-nav" aria-label="Primary navigation">
      <router-link
        v-for="(menu, index) in menus"
        :key="menu.path"
        :to="menu.path"
        class="nav-link"
        :class="{ active: $route.path === menu.path }"
      >
        <span class="nav-index">0{{ index + 1 }}</span>
        {{ $t(menu.name) }}
      </router-link>
    </nav>

    <div class="desktop-languages" aria-label="Language">
      <button
        v-for="language in languages"
        :key="$t(language.code)"
        type="button"
        :class="{ active: locale === $t(language.code) }"
        :title="$t(language.label)"
        :aria-label="$t(language.label)"
        @click="setLanguage($t(language.code))"
      >
        <img :src="language.logo" :alt="$t(language.label)" />
      </button>
    </div>

    <button
      type="button"
      class="menu-toggle"
      :aria-expanded="isMenuOpen"
      aria-label="Toggle navigation"
      @click="toggleMenu"
    >
      <span></span>
      <span></span>
    </button>
  </header>

  <button
    v-if="isMenuOpen"
    type="button"
    class="menu-backdrop"
    aria-label="Close navigation"
    @click="closeMenu"
  ></button>

  <aside class="mobile-menu" :class="{ open: isMenuOpen }" aria-label="Mobile menu">
    <div class="mobile-menu-heading">
      <span>~/navigation</span>
      <button type="button" aria-label="Close navigation" @click="closeMenu">
        <font-awesome-icon icon="times" />
      </button>
    </div>
    <nav aria-label="Mobile navigation">
      <router-link
        v-for="(menu, index) in menus"
        :key="menu.path"
        :to="menu.path"
        :class="{ active: $route.path === menu.path }"
        @click="closeMenu"
      >
        <span>0{{ index + 1 }}</span>
        {{ $t(menu.name) }}
      </router-link>
    </nav>
    <div class="mobile-languages" aria-label="Language">
      <button
        v-for="language in languages"
        :key="$t(language.code)"
        type="button"
        :class="{ active: locale === $t(language.code) }"
        :title="$t(language.label)"
        :aria-label="$t(language.label)"
        @click="setLanguage($t(language.code))"
      >
        <img :src="language.logo" :alt="$t(language.label)" />
      </button>
    </div>
    <p class="mobile-menu-foot">PORTFOLIO / 2026</p>
  </aside>
</template>

<script setup>
import { useI18n } from 'vue-i18n'
import { ref } from 'vue'
import logoES from '@/assets/images/languages/es.png'
import logoCAT from '@/assets/images/languages/cat.png'
import logoEN from '@/assets/images/languages/en.png'

const { locale } = useI18n()
const isMenuOpen = ref(false)

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

const setLanguage = (code) => {
  locale.value = code
}

const menus = [
  {
    name: 'menu.about', 
    path: '/' 
  },
  { 
    name: 'menu.experience', 
    path: '/experience' 
  },
  { 
    name: 'menu.education', 
    path: '/education' 
  },
]

const languages = [
  {
    code: 'menu.languages.spanish.code',
    label: 'menu.languages.spanish.label',
    logo: logoES
  },
  {
    code: 'menu.languages.catalan.code',
    label: 'menu.languages.catalan.label',
    logo: logoCAT
  },
  {
    code: 'menu.languages.english.code',
    label: 'menu.languages.english.label',
    logo: logoEN
  },
]
</script>

<style scoped>
.topbar {
  position: sticky;
  top: 0;
  z-index: 20;
  height: 74px;
  display: grid;
  grid-template-columns: minmax(200px, 1fr) auto minmax(120px, 1fr);
  align-items: center;
  gap: clamp(1rem, 3vw, 3rem);
  padding: 0 clamp(1rem, 4vw, 3.75rem);
  background: rgba(17, 21, 34, 0.9);
  border-bottom: 1px solid var(--ide-line);
  backdrop-filter: blur(18px);
}

.brand {
  min-width: 0;
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  color: var(--ide-text);
  text-decoration: none;
}

.brand-mark {
  width: 38px;
  height: 38px;
  display: grid;
  place-items: center;
  color: var(--ide-bg);
  background: var(--ide-violet);
  border-radius: 9px;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.8rem;
  font-weight: 800;
  box-shadow: 0 0 22px rgba(170, 150, 245, 0.2);
}

.brand-name {
  overflow: hidden;
  color: var(--ide-text);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.86rem;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.brand-cursor {
  color: var(--ide-cyan);
  animation: cursor-blink 1s steps(2, start) infinite;
}

@keyframes cursor-blink {
  to { visibility: hidden; }
}

.desktop-nav {
  height: 100%;
  display: flex;
  align-items: stretch;
  gap: 0.2rem;
}

.nav-link {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0 1rem;
  color: var(--ide-muted);
  text-decoration: none;
  font-size: 0.84rem;
  transition: color 0.18s ease, background 0.18s ease;
}

.nav-index {
  color: var(--ide-violet);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.68rem;
}

.nav-link::after {
  position: absolute;
  right: 1rem;
  bottom: 0;
  left: 1rem;
  height: 2px;
  background: var(--ide-cyan);
  content: "";
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.2s ease;
}

.nav-link:hover,
.nav-link.active {
  color: var(--ide-text);
  background: rgba(255, 255, 255, 0.025);
}

.nav-link.active::after {
  transform: scaleX(1);
}

.desktop-languages,
.mobile-languages {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 0.45rem;
}

.desktop-languages button,
.mobile-languages button {
  width: 32px;
  height: 32px;
  padding: 3px;
  overflow: hidden;
  border: 1px solid transparent;
  border-radius: 50%;
  background: transparent;
  cursor: pointer;
  transition: border-color 0.18s ease, transform 0.18s ease;
}

.desktop-languages button img,
.mobile-languages button img {
  width: 100%;
  height: 100%;
  display: block;
  border-radius: 50%;
  object-fit: cover;
}

.desktop-languages button.active,
.mobile-languages button.active {
  border-color: var(--ide-violet);
  transform: translateY(-2px);
}

.menu-toggle,
.mobile-menu,
.menu-backdrop {
  display: none;
}

@media (max-width: 800px) {
  .topbar {
    height: 66px;
    grid-template-columns: 1fr auto;
    padding-inline: 1rem;
  }

  .desktop-nav,
  .desktop-languages {
    display: none;
  }

  .menu-toggle {
    width: 42px;
    height: 42px;
    display: grid;
    align-content: center;
    justify-items: center;
    gap: 6px;
    border: 1px solid rgba(170, 150, 245, 0.45);
    border-radius: 8px;
    background: var(--ide-surface);
    cursor: pointer;
  }

  .menu-toggle span {
    width: 17px;
    height: 2px;
    background: var(--ide-text);
  }

  .mobile-menu {
    position: fixed;
    inset: 0 0 0 auto;
    z-index: 40;
    width: min(84vw, 350px);
    height: 100dvh;
    display: flex;
    flex-direction: column;
    padding: 1.25rem;
    color: var(--ide-text);
    background: #151a28;
    border-left: 1px solid var(--ide-line);
    box-shadow: -30px 0 80px rgba(0, 0, 0, 0.35);
    transform: translateX(105%);
    transition: transform 0.28s cubic-bezier(.2,.7,.25,1);
  }

  .mobile-menu.open {
    transform: translateX(0);
  }

  .mobile-menu-heading {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding-bottom: 1.1rem;
    color: var(--ide-cyan);
    border-bottom: 1px solid var(--ide-line);
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    font-size: 0.77rem;
  }

  .mobile-menu-heading button {
    width: 38px;
    height: 38px;
    color: var(--ide-text);
    border: 1px solid var(--ide-line);
    border-radius: 7px;
    background: transparent;
  }

  .mobile-menu nav {
    display: grid;
    margin: auto 0;
  }

  .mobile-menu nav a {
    display: flex;
    align-items: center;
    gap: 0.8rem;
    padding: 1.1rem 0.25rem;
    color: var(--ide-text);
    border-bottom: 1px solid var(--ide-line);
    text-decoration: none;
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  }

  .mobile-menu nav a span {
    color: var(--ide-violet);
    font-size: 0.72rem;
  }

  .mobile-menu nav a.active {
    color: var(--ide-cyan);
  }

  .mobile-languages {
    justify-content: flex-start;
    padding-top: 1.1rem;
  }

  .mobile-menu-foot {
    margin: 1.25rem 0 0;
    color: #78829c;
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    font-size: 0.65rem;
  }

  .menu-backdrop {
    position: fixed;
    inset: 0;
    z-index: 30;
    display: block;
    border: 0;
    background: rgba(4, 6, 12, 0.62);
    backdrop-filter: blur(3px);
  }
}
</style>