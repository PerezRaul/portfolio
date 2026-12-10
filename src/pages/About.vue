<template>
  <section id="about" class="about-page">
    <div class="hero-grid">
      <div class="hero-copy">
        <p class="terminal-label"><span class="terminal-dot"></span> ~/profile/about</p>
        <p class="hero-greeting">{{ $t("aboutPage.me") }}</p>
        <h1 class="hero-name"><span>{{ nameText }}</span><i aria-hidden="true"></i></h1>
        <p class="hero-role"><span class="prompt">&gt;</span> {{ roleText }}<i aria-hidden="true"></i></p>
        <p class="hero-description">{{ $t("aboutPage.description") }}</p>
        <div class="contact-links" aria-label="Contact and CV links">
          <a href="https://github.com/PerezRaul" target="_blank" rel="noopener noreferrer" :title="$t('aboutPage.socials.github')">
            <font-awesome-icon :icon="['fab', 'github']" /> <span>{{ $t("aboutPage.socials.github") }}</span>
          </a>
          <a href="https://linkedin.com/in/raúl-pérez-portolés-0612b1129" target="_blank" rel="noopener noreferrer" :title="$t('aboutPage.socials.linkedin')">
            <font-awesome-icon :icon="['fab', 'linkedin']" /> <span>{{ $t("aboutPage.socials.linkedin") }}</span>
          </a>
          <a href="tel:+34633053118" :title="$t('aboutPage.socials.phone')">
            <font-awesome-icon icon="phone" /> <span>{{ $t("aboutPage.socials.phone") }}</span>
          </a>
          <a href="mailto:raul.perez.portoles@gmail.com" :title="$t('aboutPage.socials.email')">
            <font-awesome-icon icon="envelope" /> <span>{{ $t("aboutPage.socials.email") }}</span>
          </a>
          <a :href="cvFile" download :title="$t('aboutPage.socials.cv')" class="cv-link">
            <font-awesome-icon icon="file-pdf" /> <span>{{ $t("aboutPage.socials.cv") }}</span>
          </a>
        </div>
      </div>

      <aside class="profile-console">
        <div class="console-topbar">
          <span><i></i><i></i><i></i></span>
          <small>profile.jpg</small>
          <span class="console-tag">01</span>
        </div>
        <div class="portrait-wrap">
          <img :src="profileImage" alt="Raúl Pérez Portolés" />
          <span class="portrait-glow"></span>
        </div>
        <div class="console-caption">
          <span>FULL STACK PHP DEVELOPER</span>
          <span class="availability"><i></i> {{ $t("aboutPage.availability") }}</span>
        </div>
        <div class="console-stack">
          <span>PHP</span><span>Laravel</span><span>Vue</span><span>JavaScript</span>
        </div>
      </aside>
    </div>

    <div class="about-details">
      <article class="about-note">
        <p class="eyebrow">// about.me</p>
        <p>{{ $t("aboutPage.description2") }}</p>
        <p>{{ $t("aboutPage.description3") }}</p>
      </article>

      <section class="detail-panel skills-panel">
        <header><span>02</span><h2>{{ $t("aboutPage.skills.title") }}</h2></header>
        <div class="tag-list">
          <span v-for="(skill, index) in skills" :key="index" :style="{ '--delay': `${index * 45}ms` }">
            {{ $t(skill.name) }}
          </span>
        </div>
      </section>

      <section class="detail-panel interests-panel">
        <header><span>03</span><h2>{{ $t("aboutPage.interests.title") }}</h2></header>
        <div class="tag-list">
          <span v-for="(interest, index) in interests" :key="index" :style="{ '--delay': `${index * 45}ms` }">
            {{ $t(interest.name) }}
          </span>
        </div>
      </section>
    </div>
  </section>
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import profileImage from '@/assets/images/profile/raul.jpg'
import cvFile from '@/assets/documents/cv.pdf'

const nameText = ref('')
const roleText = ref('')
const timers = []

const typeText = (target, text, delay, startDelay = 0) => {
  let index = 0
  const timeout = window.setTimeout(() => {
    const interval = window.setInterval(() => {
      target.value = text.slice(0, index + 1)
      index += 1
      if (index >= text.length) window.clearInterval(interval)
    }, delay)
    timers.push(interval)
  }, startDelay)
  timers.push(timeout)
}

onMounted(() => {
  typeText(nameText, 'Raúl Pérez Portolés', 62)
  typeText(roleText, 'Full Stack PHP Developer', 48, 650)
})

onBeforeUnmount(() => {
  timers.forEach((timer) => {
    window.clearTimeout(timer)
    window.clearInterval(timer)
  })
})

const skills = [
  {name: 'aboutPage.skills.teamWork'},
  {name: 'aboutPage.skills.feedback'},
  {name: 'aboutPage.skills.learning'},
  {name: 'aboutPage.skills.autodidact'},
  {name: 'aboutPage.skills.details'},
  {name: 'aboutPage.skills.organized'},
  {name: 'aboutPage.skills.proactive'},
];

const interests = [
  {name: 'aboutPage.interests.games'},
  {name: 'aboutPage.interests.motorbike'},
  {name: 'aboutPage.interests.series'},
  {name: 'aboutPage.interests.nature'},
  {name: 'aboutPage.interests.harryPotter'},
];
</script>

<style scoped>
.about-page {
  display: grid;
  gap: clamp(2.5rem, 6vw, 5rem);
}

.hero-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(280px, 0.85fr);
  align-items: center;
  gap: clamp(2rem, 6vw, 6rem);
  min-height: min(660px, calc(100vh - 120px));
  padding: 1rem 0 2rem;
}

.hero-copy {
  max-width: 720px;
}

.terminal-label,
.eyebrow {
  display: flex;
  align-items: center;
  gap: 0.55rem;
  margin: 0 0 2rem;
  color: var(--ide-cyan);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.75rem;
}

.terminal-dot,
.availability i {
  width: 7px;
  height: 7px;
  display: inline-block;
  border-radius: 50%;
  background: var(--ide-cyan);
  box-shadow: 0 0 12px rgba(114, 223, 210, 0.8);
}

.hero-greeting {
  margin: 0 0 0.35rem;
  color: var(--ide-muted);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: clamp(0.9rem, 1.4vw, 1.1rem);
}

.hero-name {
  min-height: 1.04em;
  margin: 0;
  color: var(--ide-text);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: clamp(2.5rem, 6.2vw, 5.75rem);
  font-weight: 700;
  line-height: 1.04;
  overflow-wrap: anywhere;
}

.hero-name i,
.hero-role i {
  display: inline-block;
  width: 0.12em;
  height: 0.88em;
  margin-left: 0.08em;
  vertical-align: -0.08em;
  background: var(--ide-violet);
  animation: type-caret 0.9s steps(2, start) infinite;
}

@keyframes type-caret {
  to { opacity: 0; }
}

.hero-role {
  min-height: 1.5em;
  margin: 0.9rem 0 0;
  color: var(--ide-violet);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: clamp(0.95rem, 1.6vw, 1.25rem);
}

.prompt {
  color: var(--ide-cyan);
}

.hero-description {
  max-width: 650px;
  margin: 1.35rem 0 0;
  color: var(--ide-muted);
  font-size: clamp(1rem, 1.4vw, 1.1rem);
  line-height: 1.75;
}

.contact-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.8rem;
}

.contact-links a {
  min-height: 42px;
  display: inline-flex;
  align-items: center;
  gap: 0.55rem;
  padding: 0 0.8rem;
  color: var(--ide-text);
  background: rgba(25, 31, 46, 0.86);
  border: 1px solid var(--ide-line);
  border-radius: 6px;
  text-decoration: none;
  font-size: 0.78rem;
  transition: border-color 0.18s ease, color 0.18s ease, transform 0.18s ease, background 0.18s ease;
}

.contact-links a svg {
  color: var(--ide-violet);
}

.contact-links a:hover {
  color: #ffffff;
  background: var(--ide-raised);
  border-color: var(--ide-violet);
  transform: translateY(-3px);
}

.contact-links a.cv-link {
  color: var(--ide-bg);
  background: var(--ide-violet);
  border-color: var(--ide-violet);
  font-weight: 700;
}

.contact-links a.cv-link svg {
  color: var(--ide-bg);
}

.contact-links a.cv-link:hover {
  background: #bdb0ff;
  box-shadow: 0 0 24px rgba(170, 150, 245, 0.25);
}

.profile-console {
  position: relative;
  max-width: 420px;
  justify-self: center;
  overflow: hidden;
  background: linear-gradient(145deg, rgba(33, 40, 60, 0.96), rgba(20, 25, 39, 0.96));
  border: 1px solid rgba(170, 150, 245, 0.24);
  border-radius: 12px;
  box-shadow: 0 28px 90px rgba(0, 0, 0, 0.35), 0 0 80px rgba(104, 87, 181, 0.08);
  animation: console-appear 0.75s ease both;
}

.profile-console::before {
  position: absolute;
  inset: 36px 0 0;
  background-image: linear-gradient(rgba(196, 205, 235, 0.035) 1px, transparent 1px);
  background-size: 100% 24px;
  content: "";
  pointer-events: none;
}

.console-topbar,
.console-caption {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.85rem 1rem;
  color: var(--ide-muted);
  border-bottom: 1px solid var(--ide-line);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.65rem;
}

.console-topbar > span:first-child {
  display: flex;
  gap: 5px;
}

.console-topbar > span:first-child i {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #ff6e7c;
}

.console-topbar > span:first-child i:nth-child(2) { background: #f2c56b; }
.console-topbar > span:first-child i:nth-child(3) { background: #70d6a5; }
.console-tag { color: var(--ide-violet); }

.portrait-wrap {
  position: relative;
  width: min(75%, 275px);
  aspect-ratio: 1;
  margin: 2rem auto 1.25rem;
  padding: 8px;
  border: 1px solid rgba(114, 223, 210, 0.45);
  border-radius: 50%;
  box-shadow: 0 0 38px rgba(114, 223, 210, 0.1), inset 0 0 30px rgba(170, 150, 245, 0.08);
}

.portrait-wrap img {
  position: relative;
  z-index: 1;
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
  object-position: center 36%;
  border-radius: 50%;
  filter: saturate(0.75) contrast(1.05);
}

.portrait-glow {
  position: absolute;
  inset: -10px;
  border: 1px dashed rgba(170, 150, 245, 0.35);
  border-radius: 50%;
  animation: slow-spin 30s linear infinite;
}

@keyframes slow-spin { to { transform: rotate(360deg); } }

@keyframes console-appear {
  from { opacity: 0; transform: translateY(14px) rotate(1deg); }
  to { opacity: 1; transform: translateY(0) rotate(0); }
}

.console-caption {
  border-top: 1px solid var(--ide-line);
  border-bottom: 0;
}

.console-caption > span:first-child { color: var(--ide-blue); }

.availability {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  color: var(--ide-cyan);
}

.availability i { width: 6px; height: 6px; }

.console-stack {
  position: relative;
  z-index: 1;
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
  padding: 0 1rem 1rem;
}

.console-stack span {
  padding: 0.3rem 0.45rem;
  color: var(--ide-muted);
  background: rgba(17, 21, 34, 0.72);
  border: 1px solid var(--ide-line);
  border-radius: 4px;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.62rem;
}

.about-details {
  display: grid;
  grid-template-columns: 1.15fr 1fr 1fr;
  gap: 1rem;
}

.about-note,
.detail-panel {
  min-width: 0;
  padding: 1.35rem;
  background: rgba(25, 31, 46, 0.72);
  border: 1px solid var(--ide-line);
  border-radius: 8px;
}

.about-note { border-left: 2px solid var(--ide-cyan); }
.about-note .eyebrow { margin-bottom: 0.75rem; color: var(--ide-cyan); }
.about-note p:not(.eyebrow) { margin: 0 0 0.75rem; color: var(--ide-muted); font-size: 0.88rem; line-height: 1.65; }
.about-note p:last-child { margin-bottom: 0; }
.detail-panel { border-top: 2px solid var(--ide-violet); }
.interests-panel { border-top-color: var(--ide-blue); }

.detail-panel header {
  display: flex;
  align-items: baseline;
  gap: 0.6rem;
  margin-bottom: 1rem;
}

.detail-panel header span {
  color: var(--ide-violet);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.68rem;
}

.detail-panel h2 { margin: 0; color: var(--ide-text); font-size: 1rem; }

.tag-list { display: flex; flex-wrap: wrap; gap: 0.45rem; }

.tag-list span {
  padding: 0.4rem 0.55rem;
  color: var(--ide-muted);
  background: rgba(114, 223, 210, 0.055);
  border: 1px solid rgba(114, 223, 210, 0.12);
  border-radius: 4px;
  font-size: 0.72rem;
  animation: tag-appear 0.4s ease both;
  animation-delay: var(--delay);
  transition: color 0.18s ease, border-color 0.18s ease, transform 0.18s ease;
}

.tag-list span:hover { color: var(--ide-cyan); border-color: var(--ide-cyan); transform: translateY(-2px); }

@keyframes tag-appear {
  from { opacity: 0; transform: translateY(6px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 900px) {
  .hero-grid { grid-template-columns: minmax(0, 1fr) minmax(240px, 0.8fr); gap: 2rem; }
  .about-details { grid-template-columns: 1fr 1fr; }
  .about-note { grid-column: 1 / -1; }
}

@media (max-width: 680px) {
  .hero-grid { grid-template-columns: 1fr; gap: 2rem; min-height: 0; }
  .hero-copy { order: 1; }
  .profile-console { order: 2; width: min(100%, 380px); }
  .hero-name { font-size: clamp(2.35rem, 10vw, 4rem); }
  .terminal-label { margin-bottom: 1.5rem; }
  .about-details { grid-template-columns: 1fr; }
  .about-note { grid-column: auto; }
}

@media (max-width: 420px) {
  .contact-links { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .contact-links a { justify-content: center; padding-inline: 0.4rem; }
  .contact-links a.cv-link { grid-column: 1 / -1; }
}
</style>