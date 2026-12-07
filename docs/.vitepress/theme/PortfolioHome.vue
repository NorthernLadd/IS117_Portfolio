<script setup>
import { withBase } from 'vitepress'

const projects = [
  {
    title: 'Hera Health',
    type: 'Backend & database design',
    icon: 'schema',
    description: 'A workout platform with a Flask API and a normalized MySQL schema for coaching and workout routines.',
    tags: ['Python', 'Flask', 'MySQL', 'React'],
    path: '/projects/hera-health.html'
  },
  {
    title: 'Pascal-like Compiler',
    type: 'Programming languages',
    icon: 'braces',
    description: 'A small language implementation that tokenizes source code, validates syntax, and evaluates conditional programs.',
    tags: ['Lexing', 'Parsing', 'Interpretation'],
    path: '/projects/pascal-compiler.html'
  },
  {
    title: 'Capsule',
    type: 'Android development',
    icon: 'capsule',
    description: 'An Android prototype that turns nearby Wikimedia Commons photos into location-based time capsules.',
    tags: ['Kotlin', 'Android', 'Prototyping'],
    path: '/projects/capsule.html'
  }
]
</script>

<template>
  <section class="shell hero" aria-labelledby="portfolio-title">
    <div class="hero-intro">
      <p class="eyebrow"><span class="eyebrow-mark" aria-hidden="true"></span> Computer Science Portfolio</p>
      <h1 id="portfolio-title">Justin Santiago<span>.</span></h1>
      <p class="hero-description">I build web backends and Android apps, and explore how programming languages work.</p>
      <div class="hero-actions">
        <a class="button button-primary" href="#selected-work">Explore my work <span aria-hidden="true">↓</span></a>
        <a class="button button-secondary" href="https://github.com/NorthernLadd">View GitHub <span aria-hidden="true">↗</span></a>
      </div>
    </div>
    <aside class="profile-panel" aria-labelledby="profile-school">
      <div class="profile-education">
        <p class="profile-label">Education</p>
        <h2 id="profile-school">New Jersey Institute of Technology</h2>
        <p class="profile-degree">Bachelor’s in Computer Science</p>
        <p class="profile-date">Expected December 2026</p>
      </div>
      <div class="profile-footer">
        <a class="text-link" :href="withBase('/skills.html')">Technical skills <span aria-hidden="true">→</span></a>
        <span class="profile-tools">Python · SQL · Kotlin</span>
      </div>
    </aside>
  </section>

  <section id="selected-work" class="work-section" aria-labelledby="work-title">
    <div class="shell">
      <div class="section-header">
        <div>
          <h2 id="work-title">Selected work</h2>
          <p>Project write-ups on databases, compilers, and mobile development.</p>
        </div>
        <a class="text-link section-link" :href="withBase('/projects/')">All projects <span aria-hidden="true">→</span></a>
      </div>

      <div class="project-grid">
        <article v-for="project in projects" :key="project.path" class="project-card">
          <div class="project-icon" :class="project.icon" aria-hidden="true">
            <span v-if="project.icon === 'braces'">{ }</span>
            <span v-else></span>
          </div>
          <p class="project-type">{{ project.type }}</p>
          <h3><a class="project-link" :href="withBase(project.path)">{{ project.title }}<span aria-hidden="true">↗</span></a></h3>
          <p class="project-description">{{ project.description }}</p>
          <ul class="tags" aria-label="Technologies and concepts">
            <li v-for="tag in project.tags" :key="tag">{{ tag }}</li>
          </ul>
        </article>
      </div>
    </div>
  </section>
</template>
