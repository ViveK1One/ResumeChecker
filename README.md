# ResumeAI — AI Resume Checker, Builder, and Application Pack

ResumeAI is a Next.js app for job seekers. Signed-in users can analyze a resume, build and export a new one, and generate a tailored Application Pack (LaTeX Lebenslauf + Anschreiben) for Germany / EU roles.

Public pages (home, pricing, sign in, sign up) are open to visitors. Analysis, the resume builder, Application Pack, and profile require an account.

- **Live site:** [https://resume-checker-v.vercel.app](https://resume-checker-v.vercel.app)
- **Source:** [https://github.com/ViveK1One/ResumeChecker](https://github.com/ViveK1One/ResumeChecker)

## Features

### Resume analysis
- Upload a PDF or DOCX resume (max 5 MB)
- AI scoring out of 100 with ATS, content, grammar, clarity, and action-verb breakdown
- Keyword gaps, section feedback, and improvement suggestions
- Industry detection and related job recommendations
- PDF report download
- Optional job-description matching (Pro / Lifetime)
- Analysis history saved to the user profile
- Free users see keyword lists locked in the result view; Pro unlocks them

### Resume builder
- Create a draft from scratch, from an uploaded resume, or from profile data
- Edit sections with live preview
- Import, duplicate, and reopen saved drafts
- Export to PDF (server-rendered LaTeX-style layout with Puppeteer) or DOCX
- One-page overflow check

### Application Pack
- Prefills from the latest resume draft
- Paste a job description and analyze match, keywords, and missing skills
- Generate a tailored LaTeX resume and cover letter
- Separate Deutsch / English language toggles for resume and letter
- Download compilable `.tex` files (photo file `photo.png` is used next to the resume)
- Free accounts get **3 full pack generations**; match analysis does not consume a pack

### Accounts and plans
- Email + password registration and sign-in (NextAuth)
- Free: **3 resume analyses** and **3 Application Packs**
- Pro / Lifetime: unlimited analyses, job-description matching, keyword gap analysis, cover letter generator, and Application Packs
- Pricing page is public; paid checkout currently shows **Coming soon**

## Access

| Area | Who can open it |
|---|---|
| Home, pricing, sign in, sign up | Anyone |
| Resume analysis (API) | Signed-in users |
| Resume builder (`/dashboard/resume-builder`) | Signed-in users |
| Application Pack (`/dashboard/application-pack`) | Signed-in users |
| Profile (`/profile`) | Signed-in users |

Visitors can open the homepage and see the upload UI. Submitting a resume without an account is rejected.

## Tech stack

- **App:** Next.js 14, React 18, TypeScript
- **Auth:** NextAuth (credentials)
- **Database:** MongoDB + Mongoose
- **AI:** Google Gemini (primary), OpenAI GPT (fallback)
- **Files:** pdf-parse, mammoth, react-dropzone
- **Exports:** jsPDF (analysis report), Puppeteer (builder PDF), docx
- **UI:** Tailwind CSS, Framer Motion, Lucide React
- **Analytics:** Vercel Analytics

## Prerequisites

- Node.js 18+
- npm
- MongoDB (Atlas recommended)
- Gemini API key (required for AI features)
- OpenAI API key (optional fallback)

## Quick start

### 1. Clone and install

```bash
git clone https://github.com/ViveK1One/ResumeChecker.git
cd ResumeChecker
npm install
```

### 2. Environment

Copy the example file and fill in your own values. Never commit real keys.

```bash
# Windows
copy env.example .env.local

# macOS / Linux
cp env.example .env.local
```

Required in `.env.local`:

- `GEMINI_API_KEY` — [Google AI Studio](https://aistudio.google.com/apikey)
- `OPENAI_API_KEY` — [OpenAI](https://platform.openai.com/api-keys) (optional fallback)
- `NEXTAUTH_SECRET` — random string, e.g. `openssl rand -base64 32`
- `NEXTAUTH_URL` — `http://localhost:3000` for local development
- `MONGODB_URI` — MongoDB connection string

### 3. Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000), create an account, then use analysis, the builder, or Application Pack.

## How AI analysis works

The server tries Gemini models first (`gemini-2.5-flash-lite`, then `gemini-2.5-flash`, then `gemini-2.0-flash-lite`). If Gemini fails, it falls back to OpenAI when `OPENAI_API_KEY` is set. The analysis result records which provider was used.

The model returns structured JSON covering overall score, ATS scores, content quality, keywords, section analysis, and (for Pro users) job-description match details.

## Project structure

```
ResumeChecker/
├── app/
│   ├── api/
│   │   ├── analyze-resume/          # Resume analysis
│   │   ├── application-pack/        # Match + LaTeX resume + cover letter
│   │   ├── auth/                    # NextAuth + registration
│   │   ├── generate-pdf/            # Analysis PDF report
│   │   ├── generate-cover-letter/   # Pro cover letter API
│   │   ├── resume-drafts/           # Builder drafts, PDF, DOCX
│   │   ├── jobs/                    # Job recommendations
│   │   ├── user/                    # Profile, history, usage
│   │   └── stripe/                  # Checkout stub (coming soon)
│   ├── auth/                        # Sign in / sign up
│   ├── dashboard/
│   │   ├── resume-builder/
│   │   └── application-pack/
│   ├── pricing/
│   ├── profile/
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── application-pack/
│   ├── resume-builder/
│   ├── ResumeUploader.tsx
│   ├── ResumeResults.tsx
│   ├── Header.tsx
│   └── Footer.tsx
├── lib/
│   ├── applicationPack/             # Prompts, LaTeX finalizers, profile mapping
│   ├── resumeDraft/                 # Draft model, preview, PDF/DOCX export
│   ├── auth.ts
│   ├── geminiClient.ts
│   └── mongodb.ts
├── models/                          # User, Resume, ResumeDraft, Review
├── env.example
├── package.json
└── README.md
```

## Main routes

| Path | Purpose |
|---|---|
| `/` | Landing page and resume upload |
| `/auth/signin`, `/auth/signup` | Account access |
| `/dashboard/resume-builder` | Build and export resumes |
| `/dashboard/application-pack` | JD match + LaTeX Lebenslauf + Anschreiben |
| `/profile` | Account, usage, analysis history |
| `/pricing` | Free / Pro / Lifetime comparison |

## Free vs paid (current behavior)

- **Free:** sign-in required; 3 analyses; 3 Application Packs; resume builder available
- **Pro / Lifetime:** unlimited analyses and packs; job-description match; keyword gap analysis; cover letter generator
- Analysis and pack counters are stored on the user record (`resumeCount`, `applicationPackCount`)
- Payments are not live yet (`/api/stripe/create-checkout` returns 503)
- Public `/api/analytics` returns counts, dates, and scores

## Deployment (Vercel)

1. Push the repo to GitHub
2. Import the project in Vercel
3. Set production environment variables: `GEMINI_API_KEY`, `OPENAI_API_KEY`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL`, `MONGODB_URI`, `NODE_ENV=production`
4. Deploy

Do not commit `.env.local`, uploaded resumes, or personal PDFs. They are gitignored.

## Security notes

- Uploads are limited to PDF/DOCX and 5 MB
- Analysis and builder APIs require a valid session
- Passwords are hashed with bcrypt
- API keys and database credentials stay in environment variables
- Full resume text is not stored after analysis

## Troubleshooting

1. **Analysis fails:** confirm `GEMINI_API_KEY` (and optional `OPENAI_API_KEY`) and restart the dev server
2. **Sign-in fails:** confirm `NEXTAUTH_SECRET`, `NEXTAUTH_URL`, and MongoDB
3. **File rejected:** use a text-based PDF or DOCX, not a scanned image
4. **Free limit reached:** the account has used its 3 analyses or 3 Application Packs
5. **LaTeX compile:** copy or download the `.tex` from Application Pack; place `photo.png` beside the resume file

## Scripts

```bash
npm run dev      # local development
npm run build    # production build
npm run start    # run production build
npm run lint     # Next.js lint
```

---

ResumeAI — AI-powered resume analysis, builder, and Germany / EU Application Pack.
