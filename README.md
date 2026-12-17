<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=24&pause=1200&color=6366F1&center=true&vCenter=true&width=620&height=50&lines=Hi%2C+I%27m+Hossam;Computational+biology+at+Cairo+University;Molecular+dynamics%2C+RNA-seq%2C+docking;Interested+in+neuroscience;Guitar+player" alt="Hi, I'm Hossam" />

<a href="mailto:hossam.mahmoud12@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
<img src="https://komarev.com/ghpvc/?username=SamDozer&label=Profile%20views&color=6366F1&style=flat-square&abbreviated=true" alt="Profile views"/>
<a href="https://github.com/SamDozer?tab=followers"><img src="https://img.shields.io/github/followers/SamDozer?label=Follow&style=social" alt="Followers"/></a>

</div>

I'm Hossam, a computational biologist at Cairo University. I work mostly on molecular dynamics, plus some RNA-seq and docking, and I'm currently doing a neuroscience internship. Most of what I build is about making an analysis something another person can rerun and check.

I play guitar, and a lot of my side projects end up being about music or about learning languages.

## Exercio

[Exercio](https://github.com/SamDozer/exercio) is the project I'm proudest of. It's an offline-first guitar practice app for Android, written in Flutter. You build a routine out of sections with time targets and exercises with tempos, practice with timers and a metronome, and the app keeps a record of what you actually played.

- Answer eight questions ("Guitar DNA") and it builds a routine on the phone. The same answers always give the same routine, with no network calls.
- The metronome runs as an Android foreground service, so it keeps going with the screen locked.
- Each attempt logs tempo, quality, fatigue and tuning, and the progress graphs come from those logs.
- No accounts, no analytics, no uploads.
- `practice_core` is plain Dart with no dependencies, and a CI check keeps it that way. The audio engine is Kotlin.

The current release is v0.1.0-beta.1. You can [download the APK](https://github.com/SamDozer/exercio/releases/latest); there's no Play Store listing yet.

## Science

- I'm currently an intern in [Pablo Jercog's team](https://sites.google.com/view/pablojercogteam/) (computational neuroscience of memory, Instituto Cajal, CSIC). I analyse calcium imaging of CA1 neurons in mice doing the 8-port maze task: how they encode place and heading, and whether that coding relates to learning a goal that changes every day.
- [crc-ca7-rnaseq-docking-md](https://github.com/SamDozer/crc-ca7-rnaseq-docking-md) follows one gene, carbonic anhydrase VII, from colorectal cancer RNA-seq (GSE50760) to zinc-aware docking and molecular dynamics. A ten-gene panel reproduced in a separate 34-patient cohort. Plain AutoDock Vina failed the redocking check and only AutoDock4Zn recovered the zinc contact. The README keeps the failed steps in.
- [MolDynX Tools](https://github.com/SamDozer/MolDynX-Tools) (formerly mdforge) takes a GROMACS simulation folder and produces an audited analysis. It picks the production run from evidence rather than file names, checks that trajectory processing didn't change anything it shouldn't have, runs structural and interface analyses plus MM-GBSA/PBSA through gmx_MMPBSA, and every number in the output traces back to a file. 66 tests run in CI on trimmed data from two 100 ns protein–protein simulations.
- [alpha-zein-md-analysis](https://github.com/SamDozer/alpha-zein-md-analysis) is an analysis pipeline for a 100 ns GROMACS simulation of an AlphaFold 3 model of α-zein (A8HNE1).
- [2D-Tumor-Angiogenesis-Simulation](https://github.com/SamDozer/2D-Tumor-Angiogenesis-Simulation) was my first Python project, from the Computational Biology Summer School in Coimbra in September 2024. It models tumor growth as diffusion, proliferation and vessel growth, solved with finite differences in Jupyter notebooks.

## Other projects

- [neural-dsp-presets](https://github.com/SamDozer/neural-dsp-presets): about 1,000 Neural DSP presets, de-duplicated and sorted into clean, distortion and band tones, with Python tools that read the preset files and classify the tones.
- [listening-queue](https://github.com/SamDozer/listening-queue): a tracker for working through a list of albums, one or two a day, with cover art.
- [music-history-anki-deck](https://github.com/SamDozer/music-history-anki-deck): a source-cited Anki deck on music history, with images and audio.
- [footuner-pro-x64](https://github.com/SamDozer/footuner-pro-x64): a dark internet radio theme for foobar2000, built on smoralis/footuner.
- [watchlist](https://github.com/SamDozer/watchlist): a self-hosted app for getting through a YouTube Watch Later backlog, in Rust with Axum, SQLite FTS5 and HTMX.
- [exam-study-guide-predictor](https://github.com/SamDozer/exam-study-guide-predictor): a Claude skill that reads your slides, past papers and Arabic or English lecture transcripts, predicts what the exam will ask, and writes the study guide.
- [gpa-calculator](https://github.com/SamDozer/gpa-calculator): a CGPA calculator and semester planner for Cairo University's Faculty of Science. It runs in the browser and your grades never leave your device.
- [anki-german-top-100-verbs](https://github.com/SamDozer/anki-german-top-100-verbs): the 100 most common German verbs with conjugations, example sentences and natural-sounding audio.
- [jercog-lab-website-upgrade](https://github.com/SamDozer/jercog-lab-website-upgrade): a redesign preview of the Jercog Lab website (computational neuroscience of memory, Instituto Cajal).

<div align="center">
  <img src="https://user-images.githubusercontent.com/74038190/212284094-e50ceae2-de86-4dd6-9f9c-a3ebcb3ede9e.gif" width="320" alt="Unproductive all day"/>
</div>

## Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![GROMACS](https://img.shields.io/badge/GROMACS-1F6FEB?style=flat-square)
![AutoDock](https://img.shields.io/badge/AutoDock-2E7D32?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Open source

I'm a firm believer in open source, which is a big part of why I like GitHub. Most of my repos are MIT licensed.

> "My work on free software is motivated by an idealistic goal: spreading freedom and cooperation."
>
> Richard Stallman

## Stats

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=SamDozer&show_icons=true&count_private=true&hide_border=true&theme=tokyonight" alt="GitHub stats"/>
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SamDozer&layout=compact&langs_count=8&hide_border=true&theme=tokyonight" alt="Top languages"/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=SamDozer&hide_border=true&theme=tokyonight" alt="GitHub streak"/>

</div>

<!-- Snake animation: run .github/workflows/snake.yml once, then uncomment.
<div align="center">
  <img src="https://raw.githubusercontent.com/SamDozer/SamDozer/output/github-contribution-grid-snake-dark.svg" alt="Snake animation"/>
</div>
-->

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6366F1,8B5CF6,A6CE39&height=100&section=footer" width="100%" alt=""/>
</div>
