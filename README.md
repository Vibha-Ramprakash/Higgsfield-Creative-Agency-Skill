<div align="center">

# 🎬 Higgsfield Creative Agency Skill

### Your in-house AI creative agency — built inside Claude Desktop

[![Install Skill](https://img.shields.io/badge/Install%20Skill-Claude%20Desktop-A8174A?style=for-the-badge&logo=anthropic&logoColor=white)](https://github.com/Vibha-Ramprakash/Higgsfield-Creative-Agency-Skill/raw/main/creative-agency-skill.skill)
[![Powered by Higgsfield](https://img.shields.io/badge/Powered%20by-Higgsfield%20AI-1a1a1a?style=for-the-badge)](https://higgsfield.ai)
[![Made by Vibha](https://img.shields.io/badge/@vibha.in.progress-Instagram-E8DFD3?style=for-the-badge&logo=instagram)](https://instagram.com/vibha.in.progress)

---

**One conversation. Zero app-switching. Studio-quality video.**

*Product ads → UGC → Hypermotion Reels → Virality scored → Brand memory saved*

</div>

---

## ✨ What This Does

This Claude skill connects directly to [Higgsfield AI](https://higgsfield.ai) and acts as your full creative agency inside a single chat window.

Tell Claude what you want to make. It picks the right model, writes a creative brief for your approval, generates the video, scores it for virality, and saves what you love to brand memory — so every session gets smarter.

**No more:**
- 🚫 Switching between tools mid-workflow
- 🚫 Wasted credits on unapproved generations
- 🚫 Starting from scratch every session
- 🚫 Guessing which AI model to use

---

## 🎯 What You Can Make

| Content Type | Example |
|---|---|
| 🎥 Hypermotion product ads | Skincare serum, beverage can, sneaker reveal |
| 📱 UGC creator videos | App demos, testimonials, talking-head with dialogue |
| 🌿 Range/collection reveals | Multi-SKU cinematic reveal Reels |
| 📸 Static visuals | Product stills, carousel frames, story graphics |
| 📅 Content calendars | Weekly posting plan with pillars + formats |
| 📊 Virality analysis | Hook score, sustain rate, focus drift diagnosis |

---

## 🚀 Installation

### Step 1 — Install Higgsfield MCP

1. Open **Claude Desktop** → Settings → Integrations → MCP Servers
2. Add a new server:
```
Name: Higgsfield
Command: npx
Args: higgsfield-mcp
```
3. Get your API key at [higgsfield.ai](https://higgsfield.ai) → Settings → API
4. Add env variable: `HIGGSFIELD_API_KEY=your_key_here`
5. Restart Claude Desktop ✅

### Step 2 — Install This Skill

1. [**⬇️ Download creative-agency-skill.skill**](https://github.com/Vibha-Ramprakash/Higgsfield-Creative-Agency-Skill/raw/main/creative-agency-skill.skill)
2. Double-click the `.skill` file — Claude Desktop installs it automatically
3. You now have `/creative-agency` available in Claude ✅

---

## 💬 Example Prompts to Try

```
"Make me a 9-second hypermotion product ad for my vitamin C serum.
Dark background, gold bottle, cinematic light reveal."
```

```
"Create a UGC video for my habit tracking app.
Creator overwhelmed, opens app, shows streak screen, comment bait CTA."
```

```
"I have 4 SKUs — do a range reveal Reel.
Dark, slow orbital arc, each product emerging from shadow."
```

```
"Make a candle ad. Extreme close-up of flame, wax pooling,
warm cozy palette. 12 seconds."
```

```
"UGC for a magnesium sleep supplement.
Hook: 'I've tried everything for sleep...' Ends on morning refresh shot."
```

---

## 🧠 How It Works

```
You: "Make me a product ad for [X]"
         ↓
Claude asks 2-3 brand questions
         ↓
Writes a creative brief → you approve
         ↓
Fires the Higgsfield job (right model, right flags)
         ↓
Runs Virality Predictor → scores hook, sustain, drift
         ↓
You approve → saved to brand memory
         ↓
Next session: Claude already knows your brand ✅
```

---

## ⚡ Credit Protection

Every generation is gated behind a **brief approval step**. Claude writes:
- Hook concept
- Visual direction
- Model + duration + format
- On-screen text + CTA
- Audio direction

You edit it, confirm it, *then* the job fires. No slot-machine spending.

---

## 📁 What's Inside the Skill

```
creative-agency-skill/
├── SKILL.md                    ← Core routing logic
├── sub-skills/
│   ├── marketing-copy/         ← Captions, hooks, ad copy
│   ├── static-visuals/         ← Images, carousels
│   ├── product-videos/         ← Hypermotion, hero ads
│   ├── ugc-videos/             ← Talking-head, testimonials
│   ├── trend-scout/            ← What's working right now
│   ├── performance-analyzer/   ← Virality post-mortem
│   └── content-calendar/       ← Posting plan + pillars
├── references/
│   ├── playbook.md             ← 77 hook templates
│   ├── video-formats.md        ← 24 video formats
│   ├── higgsfield-cheatsheet.md← Model + flag picker
│   └── algorithm-cheatsheet.md ← IG + TikTok signals
└── memory/signed-off/          ← Your brand memory (auto-builds)
```

---

## 🛠 Requirements

- [Claude Desktop](https://claude.ai/download) (Cowork mode)
- [Higgsfield AI account](https://higgsfield.ai) + API key
- Higgsfield MCP installed (see Step 1 above)

---

## 👀 See It In Action

Follow [@vibha.in.progress](https://instagram.com/vibha.in.progress) on Instagram — all video content is produced with this exact workflow.

---

## 📄 Licence: free to use, not to resell

- ✅ Use this skill to make your own videos and content, including paid client and brand work
- ✅ Change it for your own use
- ❌ Don't sell it, repackage it, or build it into a product, course, template pack, plugin or app that competes with it or with Hop Studio

This covers every version in this repo, including the ones published before 28 November 2026. None of them are for resale.

Licence: [PolyForm Shield 1.0.0](https://polyformproject.org/licenses/shield/1.0.0), full text in [`LICENSE`](LICENSE). Want to use it inside something you sell? Message me on Instagram first: [@vibha.in.progress](https://instagram.com/vibha.in.progress)

---

<div align="center">
Built by <a href="https://instagram.com/vibha.in.progress">Vibha Ramprakash</a> · <a href="https://heyfixit.ai">heyfixit.ai</a>
</div>
