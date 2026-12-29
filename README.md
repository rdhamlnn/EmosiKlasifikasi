# EmotionSense AI — EmosiKlasifikasi

Indonesian text emotion classification: a research notebook plus a Next.js web interface for
monitoring patient diary entries and flagging emotional state.

## Emotions

5 classes: **Happy, Sad, Angry, Fear, Neutral**.

## Contents

| Path | Description |
| --- | --- |
| `Untitled2.ipynb` | Research notebook: text normalization, TF-IDF features, Multinomial Naive Bayes and SVM classifiers, evaluation |
| `DatasetGabungan.csv` | Labelled Indonesian text dataset |
| `kamus_singkatan.csv` | Indonesian abbreviation/slang dictionary used for normalization |
| `src/` | Next.js 16 app: landing page, login, dashboard, psychologist view with patient list (mock data in `src/lib/mock-data.ts`) |

## Tech Stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS v4 · Radix UI · Recharts · TanStack Query ·
Python / Jupyter (notebook)

## Run the Web App

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Run the Notebook

Open `Untitled2.ipynb` in Jupyter from the repository root; it reads
`DatasetGabungan.csv` and `kamus_singkatan.csv` from the same folder.
