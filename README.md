# AI Systems Engineering in Business

Open curriculum that connects AI engineering fundamentals to business decisions and systems.

**Live site:** [ai-systems-engineering-in-business.vercel.app](https://ai-systems-engineering-in-business.vercel.app)

## What

Twenty phases (strategy → Python/ML → LLMs/agents → MLOps → capstone) as a browser-first learning site: lessons, quizzes, demos, glossary, and progress tracking. Content lives in `phases/`; the interactive UI is in `site/`.

Adapted from [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) (Rohit Ghumare), redesigned for business context.

## Why

Most AI tutorials stop at models. This curriculum frames **systems engineering** — value, risk, deployment, and operations — so learners can ship useful AI in organizations, not only notebooks.

## How to run

```bash
git clone https://github.com/salihtutun/ai-systems-engineering-in-business.git
cd ai-systems-engineering-in-business

# Option A — open files directly
open site/index.html        # macOS
start site/index.html       # Windows

# Option B — local static server
npx serve site
# or: python -m http.server 8000 --directory site
```

No build step: vanilla HTML/CSS/JS. Progress is stored in `localStorage`. Push to `main` auto-deploys on Vercel (`npx vercel --prod` for a manual deploy).

See [CONTRIBUTING.md](CONTRIBUTING.md) to add lessons, quizzes, or demos. License: MIT.

---

> Maintained by [Salih Tutun, PhD](https://github.com/salihtutun) · [Cobsmind](https://cobsmind.com/en/) · [WashU Olin](https://olin.wustl.edu)
