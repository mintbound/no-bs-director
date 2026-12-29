# 🎬 no-bs-director

**Stop typing "make it realistic" to AI.**

An open [Agent Skill](https://agentskills.io) that makes your agent think like a director and DP. You type one lazy line. It returns a prompt, beat sheet or motion code with real lenses, weight, motivated light, sound and none of the plastic.

## Before vs. After

<table>
<tr>
<th width="30%">You type</th>
<th>no-bs-director returns</th>
</tr>
<tr>
<td valign="top">

`a guy walking in rain`

</td>
<td valign="top">

Medium tracking shot at night: a man in his late 40s walks toward camera on a cracked city sidewalk, shielding a sagging paper pharmacy bag inside his open jacket, shoulders hunched, left shoe splashing harder than the right. A shoulder-held 50mm at f/2 backs away with him, bobbing slightly with each step, focus catching his face a beat late. A shopfront fluorescent tube keys him hard from one side, the other cheek falling into shadow, while a streetlamp behind turns the rain into bright streaks. Water beads in his stubble; his soaked collar clings. Sound: rain drumming an awning, wet footsteps, a bus hissing past, his breathing. One continuous shot.

**Settings:** 16:9 · 6 s

</td>
</tr>
<tr>
<td valign="top">

`cyberpunk alley`

</td>
<td valign="top">

Locked-off 24mm at hip height, f/4: a narrow service alley at 2 a.m. A tired cook in a stained tank top sits on an upturned crate, eating from a paper carton, steam rising past his chin. A half-dead magenta shop sign above him is the key light; when it stutters, only the dim orange of a distant sodium lamp remains. Dripping AC units, taped-over cables, peeling flyers, black puddles broken by each drop. Sound: compressor hum, irregular drips, the sign buzzing, a scooter two streets away.

</td>
</tr>
</table>

No "8K". No "cinematic". No "masterpiece". Just things a camera can see and a mic can hear.

## Install

Replace `YOUR_USERNAME` with the repo owner. On Windows PowerShell, use `$HOME` in place of `~`.

**Claude (web and desktop):** build the zip, then go to [claude.ai/plugins](https://claude.ai/plugins) → **Add** → **Upload plugin** (or **Customize → Skills → Upload skill**). Code execution must be turned on.

```bash
git clone https://github.com/YOUR_USERNAME/no-bs-director && zip -r no-bs-director.zip no-bs-director -x "*/.git/*"
```

**Claude Code**

```bash
git clone https://github.com/YOUR_USERNAME/no-bs-director ~/.claude/skills/no-bs-director
```

**Cursor**

```bash
git clone https://github.com/YOUR_USERNAME/no-bs-director ~/.cursor/skills/no-bs-director
```

**Gemini CLI** (enterprise and API-key users)

```bash
gemini skills install https://github.com/YOUR_USERNAME/no-bs-director.git
```

**Antigravity** (where individual Gemini CLI accounts moved in June 2026)

```bash
git clone https://github.com/YOUR_USERNAME/no-bs-director ~/.gemini/config/skills/no-bs-director
```

**Codex**

```bash
git clone https://github.com/YOUR_USERNAME/no-bs-director ~/.agents/skills/no-bs-director
```

**GitHub Copilot**

```bash
git clone https://github.com/YOUR_USERNAME/no-bs-director ~/.copilot/skills/no-bs-director
```

## Use it

Just ask, badly:

- `make a product launch video for my water bottle`
- `old man fixing a radio`
- `midjourney: coffee shop portrait`
- `remotion intro for my app`

## What happens to every shot

| Layer | The skill decides |
|---|---|
| Camera & Optics | Focal length, aperture, format, focus, one honest flaw |
| Physical Motion | Weight, follow-through, a reason for every camera move |
| Lighting & Falloff | One motivated key, contrast ratio, where shadows land |
| Surface Imperfections | Pores, scuffs, damp pavement, asymmetry |
| Pacing & Audio | Beat-timed cuts, room tone, sound from the scene |
| Anti-Slop Filter | Clichés deleted and replaced with specifics |

Three modes, picked automatically: **Single-Shot**, **Launch Film** (3–6 shot beat sheet) and **Code** (Three.js, Remotion, HyperFrames).

Written for Gemini Omni, Veo, Runway, Kling, Midjourney and Flux prompts, and tool-neutral for anything else. (OpenAI discontinued Sora in 2026; ask for it and you get a portable prompt.)

The skill writes the direction. Your video or image tool does the rendering.

## What's inside

```text
no-bs-director/
├── SKILL.md
├── references/
│   ├── camera-and-lens-physics.md
│   ├── lighting-and-texture.md
│   └── banned-ai-slop.md
└── README.md
```

## Contribute

Spotted a new flavor of AI slop? Open a PR against [`references/banned-ai-slop.md`](references/banned-ai-slop.md) with the cliché **and** its replacement.

If it saved you one re-roll, leave a ⭐.
