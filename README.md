# tocfl-materials

Personal mirror of the freely downloadable TOCFL mock tests published by the
Steering Committee for the Test of Proficiency-Huayu (SC-TOP) at
[tocfl.edu.tw](https://tocfl.edu.tw/tocfl/index.php/exam/test).

Official files are the property of SC-TOP. They are distributed free of charge
by the publisher for exam preparation. This repository exists purely for
personal practice with the
[TOCFL Examiner](https://github.com/project-computer/tocfl-examiner) app - it
is not monetized and not intended for redistribution. If you are a copyright
holder and want anything removed, open an issue and it will be taken down
promptly.

The `band-a/zh/` reading mocks 6–10 are original practice tests written for
this repository (not official TOCFL exams), covering daily life, school,
travel, health/food and work/friends at Band A level. Their answer-key PDFs
and JSON files include Thai explanations/translations for all 50 questions.

## Layout

```
band-a/            Band A (入門基礎級)
├── en/            English translated listening audio + test books
│   └── audio/     mp3 tracks
├── th/            Thai translated listening audio + test books
│   └── audio/     mp3 tracks
├── zh/            original Band A reading practice mocks 6–10
└── shared/        shared answer keys, transcripts, score tables
band-b/            Band B (進階高階級)
band-c/            Band C (流利精通級)
manifest.json      generated pack index consumed by the TOCFL Examiner app
```

The manifest is regenerated with:

```bash
node --experimental-strip-types ../tocfl-examiner/scripts/build-tocfl-manifest.ts .
```
