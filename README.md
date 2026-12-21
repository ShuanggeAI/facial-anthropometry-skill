# Facial Anthropometry & Personal Styling Skill (`SKILL.md`)

Open-source agent skill (`SKILL.md`) providing disclosed craniofacial proportion equations, 6-face-shape geometric cutoffs, classical `1.618` Golden Ratio (Phi) metrics, `FWHR` & midface compactness norms, roll-compensated canthal tilt thresholds, and CIE `L*a*b*` / `ITA°` 12-season personal colorimetry references for Claude Code, Cursor, Codex, Windsurf, and MCP-compatible AI assistants.

- **Developer & MCP Documentation** — https://facescanlab.com/developers
- **Stateless Remote MCP Server** — https://facescanlab.com/api/mcp
- **All 18 Free On-Device 478-Landmark Calculators** — https://facescanlab.com/tools

## Installation

Copy `SKILL.md` into your project or global skills folder:

```bash
mkdir -p .claude/skills/facial-anthropometry-norms
curl -fsSL https://raw.githubusercontent.com/ShuanggeAI/facial-anthropometry-skill/main/SKILL.md \
  -o .claude/skills/facial-anthropometry-norms/SKILL.md
```

## Referenced Interactive Tools & Benchmarks

- [Face Shape Detector](https://facescanlab.com/tools/face-shape) — Oval, Round, Square, Heart, Diamond & Oblong geometry
- [Facial Symmetry Test](https://facescanlab.com/tools/symmetry) — 12-pair bilateral midline deviation
- [PSL Score Calculator](https://facescanlab.com/tools/psl-score) — Objective 1.0–8.0 structural harmony scale
- [AI Attractiveness Test](https://facescanlab.com/tools/attractiveness) — Disclosed 4-pillar harmony score
- [Golden Ratio Face Calculator](https://facescanlab.com/tools/golden-ratio) — 1.618 Phi facial alignment
- [Facial Proportions & Ratios](https://facescanlab.com/tools/facial-ratios) — FWHR, midface ratio, thirds & fifths
- [Canthal Tilt Test](https://facescanlab.com/tools/canthal-tilt) — Roll-compensated eye-corner inclination
- [AI Hairstyle Finder](https://facescanlab.com/tools/hairstyle-finder) — Haircut & parting prescriptions by face shape
- [Should I Get Bangs Test](https://facescanlab.com/tools/should-i-get-bangs) — Forehead ratio & 6 virtual fringe styles
- [Seasonal Color Analysis](https://facescanlab.com/tools/color-analysis) — 12-season CIE L*a*b* virtual draping
- [Skin Tone & Undertone Analyzer](https://facescanlab.com/tools/skin-tone-analyzer) — ITA° phototype & Monk Skin Tone scale
- [Lip Shape & 1:1.6 Ratio Analyzer](https://facescanlab.com/tools/lip-shape) — Vermilion Phi ratio & 9 lip shapes
- [Eyebrow Mapping Tool](https://facescanlab.com/tools/eyebrow-mapping) — 3-ray golden-ratio brow mapping
- [Nose Shape Detector](https://facescanlab.com/tools/nose-shape) — 12 nose profiles & Farkas Nasal Index
- [True Mirror Online](https://facescanlab.com/tools/true-mirror) — Non-reversed optical webcam mirror
- [Face Shape Prevalence Statistics (CC BY 4.0)](https://facescanlab.com/blog/face-shape-statistics) — Harvard Dataverse DOI `10.7910/DVN/K3GLJH`

## License

MIT License — Created by Ray Zhang at FaceScan Lab https://facescanlab.com
