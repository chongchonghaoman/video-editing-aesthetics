# Video Editing Aesthetics

> Cross-genre video editing aesthetics, motion physics, sound sync, and 4-level QA operating system for AI agents.  
> 跨片型的底层剪辑审美、运动物理、声画卡点与四级动态审片 Agent Skill。

Most AI-generated videos look like slideshows because they stop at putting assets on a timeline. **Video Editing Aesthetics** codifies the foundational craft layer underneath—so any coding or creative agent can direct, animate, edit, and QA videos with consistent cinematic polish across software launch films, product demos, showreels, and short-form edits.

---

## Promo Film / 宣传片

Made directly with this skill (`18s · 1920×1080 @ 60fps · 126 BPM`): [assets/promo-1080p60.mp4](./assets/promo-1080p60.mp4)

---

## Install / 安装

### Agent Skills CLI (Cursor / Claude Code / Codex / OpenCode)
```bash
npx skills add chongchonghaoman/video-editing-aesthetics
```

### Manual / 手动安装
Copy `SKILL.md` (or `skills/video-editing-aesthetics/SKILL.md`) into your agent's skills directory (for example `.cursor/skills/video-editing-aesthetics/SKILL.md` or `~/.claude/skills/video-editing-aesthetics/SKILL.md`).

---

## What's Inside / 八层剪辑底盘

| Layer | Focus | Key Rules |
|---|---|---|
| **01 · Genre & Arc** | 定片型与情绪架构 | Classify genre first, 5-dimension reference breakdown, single coherent real-product arc, full reset over patching bad premises |
| **02 · Asset Floor** | 素材底线与真实感 | Native `2×–4×` UI capture / high-bitrate footage, hide cursors/carets, zero upscaled low-res screenshots or stiff AI stills |
| **03 · Space & Framing** | 构图、景别与纵深 | One focal subject per frame, wide → medium → close-up ladder, light-to-dark polarity flip, 3D thickness + angle-linked glare |
| **04 · Motion Physics** | 运动物理与转场语法 | Ban `linear` motion, `easeOutQuint` / `easeInCubic` / `easeInOutCubic`, `50–150ms` stagger, micro-motion alive-ness, zero-flash mask handoffs |
| **05 · Typography** | 排版与阅读节奏 | 4–10 char kinetic titles, `translateY + letter-spacing` tighten, enforced reading dwell floors, preloaded fonts with zero missing glyphs |
| **06 · Audio Architecture** | 声画架构与卡点 | BPM energy curve first, 3-layer sound (pad / groove / tactile SFX), beat-locked cuts within 1–2 frames, −14 LUFS / ≤ −1.0 dBTP |
| **07 · Deterministic Pipeline** | 确定性制作管线 | Frame-exact `t = frame / fps` rendering over flaky screen recording, segmented parallel renders, sRGB → BT.709 H.264 mastering |
| **08 · 4-Level Motion QA** | 四级审片与十大红线 | L1 ffprobe/loudness → L2 luminance continuity (zero white flash) → L3 0.5s contact sheet → L4 real-time playback with sound + 10 veto rules |

## Companion Skill / 配套专项技能
- `skills/product-launch-film/SKILL.md` — Concrete 18-second `1920×1080 @ 60fps` Apple/Gemini-style software launch film implementation built on top of this foundation.

## License
[MIT](./LICENSE) © 2026 Yongchong Lu (`chongchonghaoman`)
