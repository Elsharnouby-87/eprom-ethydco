# EPROM × ETHYDCO — Immersive V2
## Checkpoint
- Production baseline: eeb9656fa6ec442d2efaf69fec5574824e5e68a7
- Preservation branch: checkpoint-before-v2
- Development branch: immersive-v2
- Original engineering equations, data sets, case-study provenance, actual-data local-session policy and embedded official corporate logos are retained.

## Asset provenance
| Resource | Actual use | License / source |
|---|---|---|
| Poly Haven | studio_small_03 1K HDR; downsampled to 128×64 RGBE for compact offline lighting | CC0, https://polyhaven.com/a/studio_small_03 |
| ambientCG | Metal032 roughness map, 256×256 compressed for interactive rendering | CC0, https://ambientcg.com/view?id=Metal032 |
| Three.js | Existing bundled WebGL renderer, PBR materials, shadows, procedural geometry, camera and particle animation | MIT; existing third-party-notices |
| Inter and IBM Plex Mono | Existing embedded typefaces; original licenses preserved | SIL OFL; https://fonts.google.com/ |
| EPROM | Official logo adapted for the dark header, retained from checkpoint | Corporate branding; https://eprom.com.eg/ |
| ETHYDCO | Official artwork rendered from company publication, dark-header adaptation retained from checkpoint | Corporate branding; https://www.ethydco-eg.com/ |

## Creative direction
Reference study: Lusion (https://lusion.co/), Westeria / Studio Naam (https://studionaam.com/article/awwwards-com-honourable-mention-for-the-westeria-project/), Bruno Simon (https://bruno-simon.com/), Awwwards (https://www.awwwards.com/). Use storytelling, equipment-centric navigation and purposeful camera motion rather than copying their visual assets or designs. Codrops (https://tympanus.net/codrops/licensing/) and GSAP (https://gsap.com/standard-license/) are reference options; custom CSS and native Web Animations provide the current motion, without importing their code. Lenis is not added because the experience is scene-based and the original navigation is accessible. Blender remains an optional authoring tool; no Blender-produced models are included in this build. Sketchfab models, Freesound audio and Pixabay video are not imported: no verified engineering-accurate model or necessary commercially cleared audiovisual asset was selected. The site remains silent and self-contained for executive meetings.
## Implemented
- New editorial visual hierarchy, three technology chapter accents and prominent scene navigation.
- Actual CC0 HDR environment and material roughness maps; adapted rim, sun and hemisphere lighting.
- Day/studio lighting control, guided camera orbit, longer eased equipment fly-to, interruption on manual control, camera cleanup.
- Wet cooling-tower vapor visualization (illustrative, not a prediction of plume or evaporation).
- Direct X-ray, disassembly, thermal and flow controls using the original equipment state machine.
- Calculator comparison signal and scenario-to-equipment navigation; user-entered inputs remain local, no fabricated live sensor readings.
- Responsive mobile layout, reduced-motion support, existing WebGL/CPU renderer fallback and performance adaptation.
## Limitations
Models remain conceptual, not CAD/as-built ETHYDCO geometry or actual CFD. No claim of validated thermal fields, quantified steam plume, measured savings or site telemetry. No full photorealistic model replacement, offline external video, or imported paid assets. Visual QA and browser tests are recorded in the GitHub Actions QA run. The original site must remain available until review.
