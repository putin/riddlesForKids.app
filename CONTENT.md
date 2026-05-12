# 📚 Content Guide — Riddles for Kids

> **Site:** [riddlesforkids.app](https://riddlesforkids.app)  
> All content is free, kid-safe, and available without signup.

---

## 🔢 By the Numbers

| Metric | Count |
|---|---|
| Total Riddles | **900+** |
| Age Groups Covered | 9 (ages 4–12) |
| Difficulty Levels | 4 |
| Themes | 20+ |
| Riddle Types | 7 |
| Holiday / Season Packs | 7 |
| Curated Collections | 3 (growing) |
| Pages Generated | **900+** static HTML pages |

---

## 👶 Browse by Age

Each age has its own page with riddles matched to that developmental stage.

| Age | URL | Typical Difficulty |
|---|---|---|
| 4 years old | `/age/4` | Easy — simple objects, animals |
| 5 years old | `/age/5` | Easy — familiar words, one-clue |
| 6 years old | `/age/6` | Easy/Medium — short sentences |
| 7 years old | `/age/7` | Medium — two-step clues |
| 8 years old | `/age/8` | Medium — wider vocabulary |
| 9 years old | `/age/9` | Medium/Hard |
| 10 years old | `/age/10` | Hard — wordplay begins |
| 11 years old | `/age/11` | Hard/Tricky |
| 12 years old | `/age/12` | Tricky — logic, lateral thinking |

---

## 🎯 Browse by Difficulty

| Level | URL | Description |
|---|---|---|
| Easy | `/difficulty/easy` | Single obvious clue, familiar answer |
| Medium | `/difficulty/medium` | 2–3 clues, some abstraction |
| Hard | `/difficulty/hard` | Wordplay, double meanings |
| Tricky | `/difficulty/tricky` | Lateral thinking, misdirection |

---

## 🎨 Browse by Theme

Each theme has its own browsable page.

| Theme | URL |
|---|---|
| 🐾 Animals | `/theme/animal` |
| 🍕 Food | `/theme/food` |
| 🌿 Nature | `/theme/nature` |
| 🚀 Space | `/theme/space` |
| 🏫 School | `/theme/school` |
| 🏠 Home | `/theme/home` |
| 🌦️ Weather | `/theme/weather` |
| 🚗 Transport | `/theme/transport` |
| 🏖️ Summer | `/theme/summer` |
| 🎨 Colors | `/theme/colors` |
| 🔢 Numbers | `/theme/numbers` |
| 📖 Language | `/theme/language` |
| 🎵 Music | `/theme/music` |
| 🏆 Sports | `/theme/sports` |
| 🌍 Geography | `/theme/geography` |
| 🏰 History | `/theme/history` |
| 🔬 Science | `/theme/science` |
| 🧙 Fantasy | `/theme/fantasy` |
| 💼 Jobs | `/theme/jobs` |
| 🎭 Feelings | `/theme/feelings` |

---

## 🧩 Browse by Type

| Type | URL | Example |
|---|---|---|
| What Am I? | `/type/what-am-i` | *"I have hands but can't clap. What am I?"* |
| Math | `/type/math` | *"I'm an odd number. Take away a letter and I become even. What am I?"* |
| Logic | `/type/logic` | *"The more you take, the more you leave behind. What am I?"* |
| Rebus | `/type/rebus` | Picture-based word puzzles |
| Joke Riddle | `/type/joke` | *"Why can't Elsa have a balloon?"* |
| Animal | `/type/animal` | Riddles with animal answers |
| Brain Teaser | `/type/brain-teaser` | Multi-step lateral thinking |

---

## 🎃 Browse by Season / Holiday

| Season | URL | Best For |
|---|---|---|
| 🎄 Christmas | `/season/christmas` | Holiday games, advent |
| 🎃 Halloween | `/season/halloween` | Trick-or-treat, parties |
| 🐣 Easter | `/season/easter` | Egg hunts, spring |
| 🦃 Thanksgiving | `/season/thanksgiving` | Table games |
| ❤️ Valentine's Day | `/season/valentines` | Cards, lunchboxes |
| 🎒 Back to School | `/season/back-to-school` | First week icebreakers |
| 🎂 Birthday | `/season/birthday` | Party games |

---

## 🗂️ Curated Collections

Handpicked themed packs with editorial introductions.

### 🍕 Food Riddles
> **URL:** [/collections/food-riddles](https://riddlesforkids.app/collections/food-riddles)

186 riddles covering fruits, vegetables, snacks, meals, and kitchen items. Great for:
- Lunchbox notes
- Cooking class warm-ups
- Nutrition lesson hooks

### 🔤 Alphabet Riddles (A–Z)
> **URL:** [/collections/alphabet-riddles](https://riddlesforkids.app/collections/alphabet-riddles)

One riddle per letter, answer starting with that letter. Perfect for:
- Letter-of-the-week lessons
- Preschool alphabet walls
- Early readers (ages 4–7)

### 👶 Riddles for Small Kids (Ages 4–6)
> **URL:** [/collections/riddles-for-small-kids](https://riddlesforkids.app/collections/riddles-for-small-kids)

Gentlest riddles in the library — short, concrete, familiar answers. Perfect for:
- Bedtime
- Car rides
- First attempts at guessing games

---

## 📅 Daily Riddle

> **URL:** [/daily](https://riddlesforkids.app/daily)

- One new riddle every single day
- Automatically selected (no server needed — deterministic daily hash)
- Yesterday's answer revealed on the same page
- Full archive at [/daily/archive](https://riddlesforkids.app/daily/archive)

---

## 🖨️ Printables

> **URL:** [/printables](https://riddlesforkids.app/printables)

Print-ready riddle sheets for:
- Classroom handouts
- Lunchbox notes
- Birthday party game cards
- Scavenger hunt clues

All pages have a dedicated print stylesheet — just hit `Ctrl+P`.

---

## 🔍 How Riddles Are Tagged

Every riddle in the library carries the following metadata:

```yaml
title: "I have hands but can't clap. What am I?"
answer: "A clock"
difficulty: easy          # easy | medium | hard | tricky
ages: [6, 7, 8]           # target age range
themes: ["time", "home"]  # one or more themes
type: what-am-i           # riddle format
cognitiveLevel: L1        # L1=recall, L2=understand, L3=apply
collections: []           # curated collection slugs
```

This tagging system is what powers the 900+ auto-generated browsable pages.
