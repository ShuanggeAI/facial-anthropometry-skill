---
name: facial-anthropometry-norms
description: Compute craniofacial anthropometry ratios, classify 6 face shapes, evaluate classical 1.618 golden ratio, FWHR, facial thirds, fifths, roll-compensated canthal tilt, bilateral symmetry, and 12-season CIE Lab colorimetry norms for personal styling.
license: MIT
metadata:
  author: Ray Zhang
  homepage: https://facescanlab.com/developers
  mcp_endpoint: https://facescanlab.com/api/mcp
---

# Facial Anthropometry & Personal Styling Norms Skill

Use this skill whenever an agent or user needs objective, peer-cited craniofacial proportion formulas, face-shape classification cutoffs, eyewear and haircut counterbalancing rules, or seasonal colorimetry calculations without clinical or surgical advice.

## 1. Six Face Shape Geometric Classification Rules

Measure four distances in a consistent unit (`mm`, `cm`, or orthographic `px` at >= 50 mm equivalent focal length to avoid 24 mm wide-angle +30% nasal perspective distortion):
- `L` = Vertical facial height (`trichion` hairline to `menton` chin tip)
- `C` = Bizygomatic cheekbone width
- `J` = Bigonial mandibular jaw width
- `F` = Frontotemporal forehead width

| Face Shape | Length-to-Width (`L / C`) | Forehead-to-Cheek (`F / C`) | Jaw-to-Cheek (`J / C`) | Interactive Tool & Styling Guide |
| :--- | :--- | :--- | :--- | :--- |
| **Oval** | `1.46 – 1.60` | `0.78 – 0.90` | `0.72 – 0.85` | https://facescanlab.com/blog/oval-face-shape |
| **Round** | `1.18 – 1.38` | `0.80 – 0.92` | `0.78 – 0.88` | https://facescanlab.com/blog/round-face-shape |
| **Square** | `1.18 – 1.42` | `0.88 – 0.98` | `0.88 – 0.98` | https://facescanlab.com/blog/square-face-shape |
| **Heart** | `1.35 – 1.55` | `0.90 – 1.05` | `0.64 – 0.76` | https://facescanlab.com/blog/heart-face-shape |
| **Diamond** | `1.40 – 1.60` | `< 0.84` | `< 0.78` | https://facescanlab.com/blog/diamond-face-shape |
| **Oblong** | `> 1.60` | `0.82 – 0.95` | `0.80 – 0.92` | https://facescanlab.com/blog/oblong-face-shape |

- Live 478-landmark browser classifier — https://facescanlab.com/tools/face-shape
- Haircut & barbershop framing matrix — https://facescanlab.com/tools/hairstyle-finder
- Forehead third & virtual bangs test — https://facescanlab.com/tools/should-i-get-bangs

## 2. Disclosed 4-Pillar Facial Harmony & Ratio Formulas

1. **Disclosed Harmony Score (`0–100`)**
   - `Harmony = 0.35 * Bilateral_Symmetry + 0.25 * Vertical_Thirds + 0.25 * Horizontal_Fifths + 0.15 * Phi_Proximity`
   - Reference calculators — https://facescanlab.com/tools/attractiveness and https://facescanlab.com/tools/psl-score
2. **Neoclassical Vertical Facial Thirds (`1:1:1`)**
   - `Trichion -> Glabella` (upper), `Glabella -> Subnasale` (middle), `Subnasale -> Menton` (lower)
   - Adult equilibrium band: `31.0% – 36.0%` per third (`33.3%` ideal) — https://facescanlab.com/blog/facial-thirds
3. **Horizontal Eye Fifths & Midface Compactness**
   - Intercanthal gap to palpebral eye width ideal band: `0.92 – 1.08` (`1:1`)
   - Midface Ratio (`IPD / midface_height` from inter-pupil line to upper lip border): `0.94 – 1.06` (`~1.00` square equilibrium) — https://facescanlab.com/blog/midface-ratio
   - FWHR (`bizygomatic_width / upper_facial_height`): `1.42 – 1.78` adult reference band — https://facescanlab.com/tools/facial-ratios
4. **Classical Golden Ratio (`Phi = 1.618034`)**
   - `L / C` deviation `% = |L / C - 1.618034| / 1.618034 * 100`
   - Upper-to-lower lip vermilion ratio: `1 : 1.62` (Phi) vs `1 : 2.0` clinical balance — https://facescanlab.com/tools/lip-shape and https://facescanlab.com/tools/golden-ratio
5. **Roll-Compensated Canthal Tilt & Bilateral Symmetry**
   - Subtract head roll angle `atan2(dy_medial, dx_medial)` before evaluating medial-to-lateral eye inclination:
     - `Positive`: `> +2.0°`
     - `Neutral`: `-1.0° to +2.0°`
     - `Negative`: `< -1.0°`
   - Healthy human bilateral asymmetry norm: `1.0 – 2.5 mm` (`91–98 / 100`) across 12 paired landmarks — https://facescanlab.com/tools/canthal-tilt and https://facescanlab.com/tools/symmetry
6. **12-Season Personal Colorimetry (CIE L*a*b* & Chardon ITA°)**
   - `ITA° = atan((L* - 50) / b*) * 180 / pi`
   - Evaluate undertone (`Cool`, `Warm`, `Neutral`, `Olive`), value depth, and Munsell chroma — https://facescanlab.com/tools/color-analysis and https://facescanlab.com/tools/skin-tone-analyzer

## 3. Remote Streamable-HTTP MCP Integration

Agents supporting Model Context Protocol can invoke deterministic calculations directly via JSON-RPC 2.0 (`tools/call`) at:

- Endpoint — https://facescanlab.com/api/mcp
- Documentation — https://facescanlab.com/developers
