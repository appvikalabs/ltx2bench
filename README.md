# LTX-2 Audio-Video Workflow Benchmark

Comprehensive quality benchmark comparing **Native ComfyUI**, **Kijai**, and **RuneXX** workflows for [LTX-2 19B](https://huggingface.co/Lightricks/LTX-2) audio-video generation.

## Live Results

View the benchmark: [GitHub Pages](https://appvikalabs.github.io/ltx2bench/)

## Summary

| Modality | Input | Winner | Time |
|---|---|---|---|
| T2AV | prompt | Native Distilled | 14.8s |
| TA2AV | prompt + voice | Native Distilled | 28.7s |
| IT2AV | image + prompt | Kijai Simple | 39.6s |
| ITA2AV | image + prompt + voice | Native Distilled | 24.1s |
| V2V Extend | video + prompt | RuneXX | - |
| FFLF (lip sync) | 2 images + prompt | Native STG | ~42s |
| FMLF | 3 images + prompt | Native | 57.4s |
| V2A Foley | video + prompt | Native | 24.7s |
| Talking Avatar | image + voice + text | Native | 54.1s |

**Native wins 6/9 modalities.** Kijai wins IT2AV, RuneXX wins V2V Extend.

## Hardware

RTX PRO 6000 Blackwell 96GB VRAM. All times are warm-cache (second run, models in VRAM).

## Structure

- `index.html` - Main benchmark results with side-by-side video comparisons
- `best_folder/` - Winning workflow JSON + sample video per modality
- `latest_rune/` - All 22 RuneXX community workflows benchmarked (16/22 succeeded)
- `t2av/`, `ta2av/`, `i2av/`, etc. - Output videos per modality

## Key Findings

- **Native ComfyUI nodes** produce better quality than Kijai wrappers in most cases
- **Kijai 2-stage upscale** causes dithering artifacts and destroys audio in stage 2
- **Kijai FFLF/FMLF** has a dimension swap bug (WIDTH/HEIGHT labels reversed)
- **STGGuiderAdvanced** (layer 29) enables cross-modal lip sync in FFLF workflows
- **LTXVImgToVideo + CFGGuider cfg=1** is the most stable approach for talking avatars
- **V2A Foley** works well for sound effects, not speech
- **TTS voice clone** (Qwen3) must be muxed post-generation as LTX-2's audio decoder is unreliable for speech

## Credits

- [LTX-2](https://huggingface.co/Lightricks/LTX-2) by Lightricks
- [ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo) native nodes
- [Kijai/LTXV2_comfy](https://huggingface.co/Kijai/LTXV2_comfy) workflows
- [RuneXX/LTX-2-Workflows](https://huggingface.co/RuneXX/LTX-2-Workflows) community workflows
