<div align="center">

<img src="https://riddlesforkids.app/android-chrome-512x512.png" width="96" alt="Riddles for Kids logo" />

# Riddles for Kids

**Free, kid-safe riddles for ages 4–12 — with answers.**

[![Live Site](https://img.shields.io/badge/Live%20Site-riddlesforkids.app-orange?style=flat-square&logo=cloudflare)](https://riddlesforkids.app)
[![Built with Astro](https://img.shields.io/badge/Built%20with-Astro%204-bc52ee?style=flat-square&logo=astro)](https://astro.build)
[![Deployed on Cloudflare Pages](https://img.shields.io/badge/Hosted%20on-Cloudflare%20Pages-f38020?style=flat-square&logo=cloudflare)](https://pages.cloudflare.com)

</div>

---

## 🌐 Website

**[https://riddlesforkids.app](https://riddlesforkids.app)**

A hand-curated riddle library designed for parents, teachers, and caregivers. Every riddle is:

- ✅ **Kid-safe** — no adult jokes, no inappropriate content
- ✅ **Free** — no paywall, no signup required
- ✅ **With answers** — toggle to reveal, never spoiled by default
- ✅ **Printable** — clean print layout for classroom and lunchbox use
- ✅ **SEO-optimised** — fast static site, works offline, zero JS required to read

---

## 📖 What's on the Site

| Section | URL | Description |
|---|---|---|
| 🏠 Home | `/` | Featured riddle, browse shortcuts, daily teaser |
| 📅 Daily Riddle | `/daily` | One fresh riddle every day + yesterday's answer reveal |
| 🗂️ Collections | `/collections` | Curated packs — food, alphabet, ages 4-6, and more |
| 👶 By Age | `/age/4` … `/age/12` | Riddles filtered by target age (4–12) |
| 🎯 By Difficulty | `/difficulty/easy` | Easy / Medium / Hard / Tricky |
| 🎨 By Theme | `/theme/animal` | 20+ themes: animal, food, space, nature, school… |
| 🧩 By Type | `/type/what-am-i` | What Am I, Math, Logic, Rebus, Joke, Brain Teaser |
| 🎃 By Season | `/season/halloween` | Holiday packs: Christmas, Halloween, Easter, etc. |
| 🖨️ Printables | `/printables` | Print-ready riddle sheets |
| 📚 Archive | `/daily/archive` | Every past daily riddle with dates |

**Total riddles: 900+** and growing.

---

## ✨ Key Features

### 🗓️ Daily Riddle
A new riddle is automatically selected every day (deterministic hash, no server needed). Yesterday's answer is revealed alongside today's question — great for kids who guessed the day before.

### 🗂️ Collections
Hand-picked themed packs with editorial intros and FAQ schema markup for SEO. Current collections:

| Collection | URL |
|---|---|
| 🍕 Food Riddles | `/collections/food-riddles` |
| 🔤 Alphabet Riddles | `/collections/alphabet-riddles` |
| 👶 Riddles for Small Kids | `/collections/riddles-for-small-kids` |

### 🔍 Browse by Anything
Every riddle is tagged with **age, difficulty, theme, type, season, and cognitive level**. Each tag generates a dedicated landing page — over 900 pages total.

### 🖨️ Print Support
Every page has a print stylesheet. Teachers can print full riddle sets with answers on the back.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | [Astro 4](https://astro.build) (static output) |
| Styling | [Tailwind CSS 3](https://tailwindcss.com) |
| Content | Markdown + Astro Content Collections |
| Hosting | [Cloudflare Pages](https://pages.cloudflare.com) |
| CI/CD | GitHub Actions (push to `main` → auto deploy) |
| Schema | JSON-LD (FAQPage, ItemList, BreadcrumbList) |

→ More details in [TECH.md](./TECH.md)

---

## 📁 Content Structure

```
src/content/riddles/          # 900+ riddle Markdown files
src/data/collections.ts       # Collections registry
src/pages/
  index.astro                 # Homepage
  daily/index.astro           # Daily riddle
  collections/[slug].astro    # Collection pages
  age/[age]/                  # Age-filtered pages
  difficulty/[level]/         # Difficulty pages
  theme/[theme]/              # Theme pages
  season/[season].astro       # Season pages
```

→ Full content breakdown in [CONTENT.md](./CONTENT.md)

---

## 📬 Contact

- **Email:** hello@riddlesforkids.app
- **Website:** [riddlesforkids.app](https://riddlesforkids.app)

---

<div align="center">
Made with ❤️ for curious kids everywhere.
</div>
