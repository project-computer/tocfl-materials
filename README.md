# tocfl-materials

Personal mirror of the freely downloadable TOCFL mock tests published by the
Steering Committee for the Test of Proficiency-Huayu (SC-TOP) at
[tocfl.edu.tw](https://tocfl.edu.tw/tocfl/index.php/exam/test).

All files are the property of SC-TOP. They are distributed free of charge by
the publisher for exam preparation. This repository exists purely for personal
practice with the [Examiner](https://github.com/project-computer/examiner) app
- it is not monetized and not intended for redistribution. If you are a
copyright holder and want anything removed, open an issue and it will be taken
down promptly.

## Layout

```
band-a/            Band A (入門基礎級)
├── en/            English translated listening audio + test books
│   └── audio/     mp3 tracks
├── th/            Thai translated listening audio + test books
│   └── audio/     mp3 tracks
└── shared/        shared answer keys, transcripts, score tables
band-b/            Band B (進階高階級)
band-c/            Band C (流利精通級)
manifest.json      generated pack index consumed by the Examiner app
```

The manifest is regenerated with:

```bash
node --experimental-strip-types ../examiner/scripts/build-tocfl-manifest.ts .
```
