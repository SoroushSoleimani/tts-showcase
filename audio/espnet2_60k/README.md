# Persian ESPnet2 VITS — 60k listening samples

This package contains nine generated WAV files: three held-out Persian
utterances synthesized with three VITS inference profiles.

## Transcripts

### Sample A — `manatts_1-112_3ae7d2122b`

> به صورت چاپ درشت‌خط برای افراد کم‌بینا

### Sample B — `manatts_1-7_4fb68df5cf`

> دروغ چرا، به نظر نگارنده

### Sample C — `manatts_104-48_ad27f57977`

> بر اساس آموزش‌هایی که به ما داده‌شده است؛ گلبال یک ورزش بی‌هوازی به حساب می‌آید که تمام پارامترهای آمادگی جسمانی را باید در بر داشته باشد.

## Inference profiles

| Profile | `noise_scale` | `noise_scale_dur` |
| --- | ---: | ---: |
| Crisp | 0.25 | 0.60 |
| Balanced | 0.40 | 0.70 |
| Expressive | 0.55 | 0.80 |

All files are 16-bit mono PCM WAV at 44.1 kHz. The model is an ESPnet2
full-band VITS system trained on 8,000 ManaTTS utterances for 60,000
iterations. These samples are intended for qualitative comparison.

Completed Kaggle run:
https://www.kaggle.com/code/melikaparhiz/persian-espnet2-vits-quality-60k
