# SimplifAI

SimplifAI is a React-based MVP web app for students, researchers, and language learners who want help reading complex material. Users can upload a PDF or TXT file, paste text, or open built-in reading samples, then simplify difficult words in context and turn them into vocabulary practice.

## Tagline
Read smarter. Learn faster.

## Core features
- Responsive landing page with product storytelling and CTA.
- Single-page React app with in-memory state only.
- PDF upload, TXT upload, and manual paste input.
- Split reader with original text and simplified text.
- Highlight mode and replace mode.
- Simplification intensity toggle: Basic, Moderate, Advanced.
- Vocabulary drawer with meaning, pronunciation, synonyms, example, and simplification reason.
- My Vocabulary section with mastered, unmastered, favorite words, and revision history support.
- Quiz module with generated multiple-choice practice and downloadable report.
- In-app library with sample reading content.
- Dashboard with stat cards and weekly progress chart.
- Dark and light mode.
- Browser speech support for text-to-speech and pronunciation.

## Tech stack
- React + Vite
- Tailwind via CDN for fast MVP styling
- Recharts for dashboard chart
- pdfjs-dist for PDF text extraction fallback support
- lucide-react for icons

## Folder structure
```text
simplifai/
├── public/
├── src/
│   ├── components/
│   │   ├── Dashboard.jsx
│   │   ├── Footer.jsx
│   │   ├── HeroSection.jsx
│   │   ├── LandingSections.jsx
│   │   ├── LibrarySection.jsx
│   │   ├── Navbar.jsx
│   │   ├── ProfileSection.jsx
│   │   ├── QuizPanel.jsx
│   │   ├── ReaderView.jsx
│   │   ├── UploadPanel.jsx
│   │   ├── VocabularyDrawer.jsx
│   │   └── VocabularySection.jsx
│   ├── data/
│   │   ├── libraryData.js
│   │   ├── mockText.js
│   │   └── simplificationDictionary.js
│   ├── App.jsx
│   ├── main.jsx
│   ├── styles.css
│   └── utils.js
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## How the simplification engine works
1. A local dictionary maps difficult words to simpler alternatives.
2. A lightweight difficulty score estimates which words should be simplified.
3. The selected intensity adjusts the threshold.
4. The reader either highlights difficult words or replaces them with simpler ones.
5. Each matched word becomes a vocabulary learning item.

## PDF note
The app includes a PDF parsing function using `pdfjs-dist`. If PDF extraction fails in a demo environment, the app falls back gracefully and prompts the user to paste text or use TXT input. The parsing utility is isolated in `src/utils.js`, so it can be upgraded later with a stronger parsing or OCR pipeline.

## Future scope
- Sentence-level LLM simplification.
- Better academic phrase rewriting.
- Multilingual support.
- Teacher mode with assignments and review analytics.
- Backend persistence and authentication.
- Stronger PDF parsing, OCR, and annotation export.

## Run locally
```bash
npm install
npm run dev
```

## Demo notes
- No localStorage or sessionStorage is used.
- State resets on refresh by design.
- Mock data is included for the library, starter text, dashboard metrics, and vocabulary practice.
