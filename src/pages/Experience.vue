<template>
  <section id="experience" class="experience-page">
    <header class="page-heading">
      <p class="terminal-label"><span class="terminal-dot"></span> ~/career/work.log</p>
      <h1>{{ $t("experiencePage.title") }}</h1>
    </header>

    <div class="timeline">
      <article
        v-for="(experience, index) in experiences"
        :key="index"
        class="experience-entry"
        :style="{ '--delay': `${index * 65}ms` }"
      >
        <div class="timeline-marker"><span>{{ String(index + 1).padStart(2, '0') }}</span></div>
        <div class="entry-panel">
          <div class="entry-main">
            <header class="entry-heading">
              <img :src="experience.logo" :alt="$t(experience.company)" :title="$t(experience.company)" />
              <div>
                <h2>{{ $t(experience.role) }}</h2>
                <p>{{ $t(experience.company) }}</p>
              </div>
              <time>{{ $t(experience.years) }}</time>
            </header>
            <p class="entry-description">{{ $t(experience.description) }}</p>
          </div>
          <aside class="entry-stack">
            <h3><span>&lt;/&gt;</span> {{ $t("experiencePage.technologies.title") }}</h3>
            <div class="tech-list">
              <span v-for="(technology, techIndex) in experience.technologies" :key="techIndex" :title="$t(technology.name)">
                <img :src="technology.logo" :alt="$t(technology.name)" />
              </span>
            </div>
          </aside>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup>
import logoRna from "@/assets/images/experiences/rna.png";
import logoHoyvoy from "@/assets/images/experiences/hoyvoy.png";
import logoBbva from "@/assets/images/experiences/bbva.png";
import logoMitsubishi from "@/assets/images/experiences/mitsubishi.png";
import logoCsym from "@/assets/images/experiences/csym.png";
import logoGlobalHoldings from "@/assets/images/experiences/globalHoldings.png";
import logoJesuites from "@/assets/images/experiences/fje.jpeg";
import logoInformaticaBellvitge from "@/assets/images/experiences/informaticaBellvitge.png";
import logoPhp from "@/assets/images/technologies/php.png";
import logoLaravel from "@/assets/images/technologies/laravel.png";
import logoJquery from "@/assets/images/technologies/jquery.png";
import logoJavascript from "@/assets/images/technologies/javascript.png";
import logoVue from "@/assets/images/technologies/vue.png";
import logoHtml from "@/assets/images/technologies/html.png";
import logoCss from "@/assets/images/technologies/css.png";
import logoBootstrap from "@/assets/images/technologies/bootstrap.png";
import logoDocker from "@/assets/images/technologies/docker.png";
import logoGit from "@/assets/images/technologies/git.png";
import logoGithub from "@/assets/images/technologies/github.png";
import logoBitbucket from "@/assets/images/technologies/bitbucket.png";
import logoGitlab from "@/assets/images/technologies/gitlab.png";
import logoClickup from "@/assets/images/technologies/clickup.svg";
import logoAws from "@/assets/images/technologies/aws.png";
import logoRedis from "@/assets/images/technologies/redis.png";
import logoMysql from "@/assets/images/technologies/mysql.png";
import logoJira from "@/assets/images/technologies/jira.png";
import logoJenkins from "@/assets/images/technologies/jenkins.png";
import logoApache from "@/assets/images/technologies/apache.png";
import logoApple from "@/assets/images/technologies/apple.png";
import logoPowershell from "@/assets/images/technologies/powershell.png";
import logoPutty from "@/assets/images/technologies/putty.png";
import logoSqlServer from "@/assets/images/technologies/sqlserver.png";
import logoUbuntu from "@/assets/images/technologies/ubuntu.png";
import logoWindows from "@/assets/images/technologies/windows.png";

const experiences = [
  {
    logo: logoRna,
    role: "experiencePage.rna.role",
    company: "experiencePage.rna.company",
    years: "experiencePage.rna.years",
    description: "experiencePage.rna.description",
    technologies: [
      {
        name: "experiencePage.technologies.php",
        logo: logoPhp,
      },
      {
        name: "experiencePage.technologies.laravel",
        logo: logoLaravel,
      },
      {
        name: "experiencePage.technologies.vue",
        logo: logoVue,
      },
      {
        name: "experiencePage.technologies.javascript",
        logo: logoJavascript,
      },
      {
        name: "experiencePage.technologies.html",
        logo: logoHtml,
      },
      {
        name: "experiencePage.technologies.css",
        logo: logoCss,
      },
      {
        name: "experiencePage.technologies.bootstrap",
        logo: logoBootstrap,
      },
      {
        name: "experiencePage.technologies.mysql",
        logo: logoMysql,
      },
      {
        name: "experiencePage.technologies.git",
        logo: logoGit,
      },
      {
        name: "experiencePage.technologies.bitbucket",
        logo: logoBitbucket,
      },
      {
        name: "experiencePage.technologies.clickup",
        logo: logoClickup,
      },
      {
        name: "experiencePage.technologies.aws",
        logo: logoAws,
      },
      {
        name: "experiencePage.technologies.docker",
        logo: logoDocker,
      },
    ],
  },
  {
    logo: logoHoyvoy,
    role: "experiencePage.hoyvoy.role",
    company: "experiencePage.hoyvoy.company",
    years: "experiencePage.hoyvoy.years",
    description: "experiencePage.hoyvoy.description",
    technologies: [
      {
        name: "experiencePage.technologies.php",
        logo: logoPhp,
      },
      {
        name: "experiencePage.technologies.laravel",
        logo: logoLaravel,
      },
      {
        name: "experiencePage.technologies.vue",
        logo: logoVue,
      },
      {
        name: "experiencePage.technologies.javascript",
        logo: logoJavascript,
      },
      {
        name: "experiencePage.technologies.jquery",
        logo: logoJquery,
      },
      {
        name: "experiencePage.technologies.html",
        logo: logoHtml,
      },
      {
        name: "experiencePage.technologies.css",
        logo: logoCss,
      },
      {
        name: "experiencePage.technologies.bootstrap",
        logo: logoBootstrap,
      },
      {
        name: "experiencePage.technologies.mysql",
        logo: logoMysql,
      },
      {
        name: "experiencePage.technologies.redis",
        logo: logoRedis,
      },
      {
        name: "experiencePage.technologies.git",
        logo: logoGit,
      },
      {
        name: "experiencePage.technologies.bitbucket",
        logo: logoBitbucket,
      },
      {
        name: "experiencePage.technologies.github",
        logo: logoGithub,
      },
      {
        name: "experiencePage.technologies.docker",
        logo: logoDocker,
      },
    ],
  },
  {
    logo: logoBbva,
    role: "experiencePage.bbva.role",
    company: "experiencePage.bbva.company",
    years: "experiencePage.bbva.years",
    description: "experiencePage.bbva.description",
    technologies: [
      {
        name: "experiencePage.technologies.javascript",
        logo: logoJavascript,
      },
      {
        name: "experiencePage.technologies.jquery",
        logo: logoJquery,
      },
      {
        name: "experiencePage.technologies.html",
        logo: logoHtml,
      },
      {
        name: "experiencePage.technologies.css",
        logo: logoCss,
      },
      {
        name: "experiencePage.technologies.git",
        logo: logoGit,
      },
      {
        name: "experiencePage.technologies.github",
        logo: logoGithub,
      },
      {
        name: "experiencePage.technologies.jira",
        logo: logoJira,
      },
      {
        name: "experiencePage.technologies.jenkins",
        logo: logoJenkins,
      },
    ],
  },
  {
    logo: logoMitsubishi,
    role: "experiencePage.mitsubishi.role",
    company: "experiencePage.mitsubishi.company",
    years: "experiencePage.mitsubishi.years",
    description: "experiencePage.mitsubishi.description",
    technologies: [
      {
        name: "experiencePage.technologies.php",
        logo: logoPhp,
      },
      {
        name: "experiencePage.technologies.javascript",
        logo: logoJavascript,
      },
      {
        name: "experiencePage.technologies.jquery",
        logo: logoJquery,
      },
      {
        name: "experiencePage.technologies.html",
        logo: logoHtml,
      },
      {
        name: "experiencePage.technologies.css",
        logo: logoCss,
      },
      {
        name: "experiencePage.technologies.bootstrap",
        logo: logoBootstrap,
      },
      {
        name: "experiencePage.technologies.mysql",
        logo: logoMysql,
      },
      {
        name: "experiencePage.technologies.git",
        logo: logoGit,
      },
      {
        name: "experiencePage.technologies.bitbucket",
        logo: logoBitbucket,
      },
    ],
  },
  {
    logo: logoCsym,
    role: "experiencePage.csm.role",
    company: "experiencePage.csm.company",
    years: "experiencePage.csm.years",
    description: "experiencePage.csm.description",
    technologies: [
      {
        name: "experiencePage.technologies.apache",
        logo: logoApache,
      },
      {
        name: "experiencePage.technologies.powershell",
        logo: logoPowershell,
      },
      {
        name: "experiencePage.technologies.putty",
        logo: logoPutty,
      },
      {
        name: "experiencePage.technologies.sqlserver",
        logo: logoSqlServer,
      },
      {
        name: "experiencePage.technologies.ubuntu",
        logo: logoUbuntu,
      },
      {
        name: "experiencePage.technologies.windows",
        logo: logoWindows,
      },
      {
        name: "experiencePage.technologies.jira",
        logo: logoJira,
      },
    ],
  },
  {
    logo: logoGlobalHoldings,
    role: "experiencePage.globalHoldings.role",
    company: "experiencePage.globalHoldings.company",
    years: "experiencePage.globalHoldings.years",
    description: "experiencePage.globalHoldings.description",
    technologies: [
      {
        name: "experiencePage.technologies.php",
        logo: logoPhp,
      },
      {
        name: "experiencePage.technologies.javascript",
        logo: logoJavascript,
      },
      {
        name: "experiencePage.technologies.jquery",
        logo: logoJquery,
      },
      {
        name: "experiencePage.technologies.html",
        logo: logoHtml,
      },
      {
        name: "experiencePage.technologies.css",
        logo: logoCss,
      },
      {
        name: "experiencePage.technologies.bootstrap",
        logo: logoBootstrap,
      },
      {
        name: "experiencePage.technologies.mysql",
        logo: logoMysql,
      },
      {
        name: "experiencePage.technologies.git",
        logo: logoGit,
      },
      {
        name: "experiencePage.technologies.github",
        logo: logoGithub,
      },
    ],
  },
  {
    logo: logoJesuites,
    role: "experiencePage.jesuitesEducacio.role",
    company: "experiencePage.jesuitesEducacio.company",
    years: "experiencePage.jesuitesEducacio.years",
    description: "experiencePage.jesuitesEducacio.description",
    technologies: [
      {
        name: "experiencePage.technologies.php",
        logo: logoPhp,
      },
      {
        name: "experiencePage.technologies.javascript",
        logo: logoJavascript,
      },
      {
        name: "experiencePage.technologies.jquery",
        logo: logoJquery,
      },
      {
        name: "experiencePage.technologies.html",
        logo: logoHtml,
      },
      {
        name: "experiencePage.technologies.css",
        logo: logoCss,
      },
      {
        name: "experiencePage.technologies.bootstrap",
        logo: logoBootstrap,
      },
      {
        name: "experiencePage.technologies.mysql",
        logo: logoMysql,
      },
      {
        name: "experiencePage.technologies.git",
        logo: logoGit,
      },
      {
        name: "experiencePage.technologies.bitbucket",
        logo: logoBitbucket,
      },
      {
        name: "experiencePage.technologies.gitlab",
        logo: logoGitlab,
      },
    ],
  },
  {
    logo: logoInformaticaBellvitge,
    role: "experiencePage.informaticaBellvitge.role",
    company: "experiencePage.informaticaBellvitge.company",
    years: "experiencePage.informaticaBellvitge.years",
    description: "experiencePage.informaticaBellvitge.description",
    technologies: [
      {
        name: "experiencePage.technologies.php",
        logo: logoPhp,
      },
      {
        name: "experiencePage.technologies.javascript",
        logo: logoJavascript,
      },
      {
        name: "experiencePage.technologies.jquery",
        logo: logoJquery,
      },
      {
        name: "experiencePage.technologies.html",
        logo: logoHtml,
      },
      {
        name: "experiencePage.technologies.css",
        logo: logoCss,
      },
      {
        name: "experiencePage.technologies.bootstrap",
        logo: logoBootstrap,
      },
      {
        name: "experiencePage.technologies.mysql",
        logo: logoMysql,
      },
      {
        name: "experiencePage.technologies.git",
        logo: logoGit,
      },
      {
        name: "experiencePage.technologies.bitbucket",
        logo: logoBitbucket,
      },
      {
        name: "experiencePage.technologies.ubuntu",
        logo: logoUbuntu,
      },
      {
        name: "experiencePage.technologies.windows",
        logo: logoWindows,
      },
      {
        name: "experiencePage.technologies.apache",
        logo: logoApache,
      },
    ],
  },
];
</script>

<style scoped>
.experience-page { display: grid; gap: 2rem; padding-bottom: 3rem; }

.page-heading {
  position: relative;
  display: flex;
  align-items: end;
  justify-content: space-between;
  gap: 1rem;
  padding: 1.15rem 0 1rem;
  border-bottom: 1px solid var(--ide-line);
}

.terminal-label {
  position: absolute;
  top: -0.75rem;
  left: 0;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin: 0;
  color: var(--ide-cyan);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.7rem;
}

.terminal-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--ide-cyan); box-shadow: 0 0 10px var(--ide-cyan); }

.page-heading h1 {
  margin: 0;
  color: var(--ide-text);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: clamp(2.5rem, 6vw, 5rem);
  line-height: 1;
}

.timeline { position: relative; display: grid; gap: 1rem; }

.timeline::before {
  position: absolute;
  top: 1.25rem;
  bottom: 1.25rem;
  left: 22px;
  width: 1px;
  background: linear-gradient(var(--ide-violet), rgba(170, 150, 245, 0.08));
  content: "";
}

.experience-entry {
  position: relative;
  display: grid;
  grid-template-columns: 46px minmax(0, 1fr);
  gap: 0.8rem;
  animation: entry-enter 0.48s ease both;
  animation-delay: var(--delay);
}

.timeline-marker {
  position: relative;
  z-index: 1;
  width: 46px;
  height: 46px;
  display: grid;
  place-items: center;
  color: var(--ide-cyan);
  background: var(--ide-bg);
  border: 1px solid rgba(114, 223, 210, 0.45);
  border-radius: 50%;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.66rem;
  box-shadow: 0 0 18px rgba(114, 223, 210, 0.08);
}

.entry-panel {
  min-width: 0;
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(180px, 0.32fr);
  background: rgba(25, 31, 46, 0.84);
  border: 1px solid var(--ide-line);
  border-radius: 9px;
  transition: border-color 0.2s ease, transform 0.2s ease, box-shadow 0.2s ease;
}

.entry-panel:hover {
  transform: translateY(-2px);
  border-color: rgba(170, 150, 245, 0.42);
  box-shadow: 0 12px 35px rgba(0, 0, 0, 0.18);
}

.entry-main { min-width: 0; padding: 1.2rem 1.3rem; }

.entry-heading {
  display: grid;
  grid-template-columns: 46px minmax(0, 1fr) auto;
  align-items: center;
  gap: 0.85rem;
}

.entry-heading img {
  width: 46px;
  height: 46px;
  object-fit: contain;
  padding: 5px;
  background: #f7f8fb;
  border-radius: 7px;
}

.entry-heading h2 { margin: 0 0 0.25rem; color: var(--ide-text); font-size: clamp(0.95rem, 1.7vw, 1.12rem); }
.entry-heading p { margin: 0; color: var(--ide-violet); font-size: 0.82rem; }

.entry-heading time {
  padding: 0.4rem 0.55rem;
  color: var(--ide-cyan);
  background: rgba(114, 223, 210, 0.07);
  border: 1px solid rgba(114, 223, 210, 0.14);
  border-radius: 4px;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.65rem;
  text-align: center;
}

.entry-description { margin: 1rem 0 0; color: var(--ide-muted); font-size: 0.86rem; line-height: 1.65; }

.entry-stack {
  padding: 1.2rem;
  border-left: 1px solid var(--ide-line);
}

.entry-stack h3 {
  margin: 0 0 0.75rem;
  color: var(--ide-muted);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.68rem;
  font-weight: 500;
  text-transform: uppercase;
}

.entry-stack h3 span { margin-right: 0.4rem; color: var(--ide-cyan); }
.tech-list { display: flex; flex-wrap: wrap; gap: 0.4rem; }

.tech-list span {
  width: 34px;
  height: 34px;
  display: grid;
  place-items: center;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid var(--ide-line);
  border-radius: 5px;
  transition: transform 0.18s ease, border-color 0.18s ease;
}

.tech-list span:hover { transform: translateY(-3px); border-color: var(--ide-cyan); }
.tech-list img { width: 22px; height: 22px; object-fit: contain; }

@keyframes entry-enter {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 760px) {
  .entry-panel { grid-template-columns: 1fr; }
  .entry-stack { padding: 0 1.2rem 1rem; border-left: 0; }
  .entry-heading { grid-template-columns: 42px minmax(0, 1fr); }
  .entry-heading img { width: 42px; height: 42px; }
  .entry-heading time { grid-column: 2; justify-self: start; }
}

@media (max-width: 500px) {
  .page-heading { align-items: start; flex-direction: column; padding-top: 1.25rem; }
  .experience-entry { grid-template-columns: 36px minmax(0, 1fr); gap: 0.55rem; }
  .timeline::before { left: 17px; }
  .timeline-marker { width: 36px; height: 36px; font-size: 0.58rem; }
  .entry-main { padding: 1rem; }
  .entry-heading { gap: 0.65rem; }
}
</style>
