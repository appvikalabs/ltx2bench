# Best LTX-2 Workflows

Each folder contains the winning workflow (`workflow.json`) and a sample output (`sample.mp4`) for that modality.

| Folder | Modality | Input | Winner | Time | Resolution |
|---|---|---|---|---|---|
| `t2av/` | Text to Audio-Video | prompt | Native Distilled | 14.8s | 1280x704 |
| `ta2av/` | Text+Audio to Audio-Video | prompt + voice audio | Native Distilled | 28.7s | 1280x704 |
| `it2av/` | Image+Text to Audio-Video | image + prompt | Kijai Simple | 39.6s | 1280x704 |
| `ita2av/` | Image+Text+Audio to Audio-Video | image + prompt + voice | Native Distilled | 24.1s | 1280x704 |
| `v2v_extend/` | Video Extension | video + prompt | RuneXX | - | original |
| `fflf/` | First-Last Frame (lip sync) | 2 images + prompt | Native STG | ~42s | 1280x768 |
| `fmlf/` | First-Mid-Last Frame | 3 images + prompt | Native | 57.4s | 1280x768 |
| `v2a_foley/` | Video to Audio (Foley) | video + prompt | Native | 24.7s | original |
| `talking_avatar/` | Talking Avatar | image + voice + text | Native | 54.1s | 1280x768 |

All benchmarked on RTX PRO 6000 Blackwell 96GB. Warm-cache times (second run, models in VRAM).
