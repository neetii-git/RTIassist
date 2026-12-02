# RTIAssist

Write a Right to Information (RTI) application in a few minutes, in your own language, addressed to the right government department.

Live demo: [assistrti.vercel.app](https://assistrti.vercel.app)

Filing an RTI in India is harder than it should be. You need to know which department handles your issue, who its Public Information Officer (PIO) is, and how to word the request so it's legally valid. Most people give up somewhere in there. RTIAssist handles that part. You describe the problem by voice or text, it figures out the right authority, and it writes a draft you can file. It covers all 36 states and union territories.

I built this at a hackathon and did the whole thing myself: the Next.js front end, the AI pipeline that matches complaints to departments, multilingual support and PDF export.

<!-- Add a screenshot here: save it as public/images/screenshot.png and uncomment the next line -->
<!-- ![RTIAssist screenshot](public/images/screenshot.png) -->

## Features

- Voice or text input in 12 Indian languages, including Hindi, Tamil, Telugu, Bengali, Marathi, Kannada, Malayalam and Urdu
- Picks the right department based on what the complaint is actually about, not just the words used
- Shows a confidence score and a short reason for every match
- Writes the RTI in proper legal format, in the user's language
- PDF export, plus a link to the correct state RTI portal
- Accounts and a dashboard to save drafts and track applications
- A chatbot for questions about the RTI process
- An India map to browse departments by state

## Example

| | |
|---|---|
| Input | "The main road in my locality hasn't been repaired for 2 years despite multiple complaints." |
| Mapped to | Public Works Department (PWD) |
| Confidence | 98% |
| Reason | Road maintenance in a locality falls under the State/UT PWD. |

## How it works

1. An LLM reads the complaint and pulls out the main issue, the location and any useful details.
2. That issue is checked against a database of departments and PIO offices for every state and UT. The model picks the best fit, so something like "dirty water" goes to the municipal corporation or water board even if the user never mentions them.
3. The RTI application is generated in the user's language.
4. The user downloads it as a PDF or goes straight to the portal to file it.

Department matching uses Llama 3.3 70B on Groq with JSON output and a low temperature, so the same complaint gives the same result. Translation and the chatbot use Llama 3.1 8B since they don't need the bigger model.

## Tech stack

| Layer | Tools |
|---|---|
| Framework | Next.js (App Router), React, TypeScript |
| Styling | Tailwind CSS, Framer Motion |
| AI | Groq SDK (Llama 3.3 70B, Llama 3.1 8B) |
| Database | PostgreSQL on Supabase, Prisma ORM |
| Auth | NextAuth (email/password and Google) |
| PDF | jsPDF, html2canvas |
| Maps | react-simple-maps, d3-geo |
| Hosting | Vercel |

## Running it locally

```bash
git clone https://github.com/neetii-git/RTIassist.git
cd RTIassist
npm install
cp .env.example .env.local   # add your keys here
npx prisma generate
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

### Environment variables

Everything is listed in [`.env.example`](.env.example). The ones you need to get started:

| Variable | Used for |
|---|---|
| `GROQ_API_KEY` | AI calls (free key at [console.groq.com](https://console.groq.com)) |
| `DATABASE_URL` | Postgres connection string, e.g. from Supabase |
| `NEXTAUTH_SECRET`, `NEXTAUTH_URL` | Sign-in |

`.env.local` is in `.gitignore`, so your keys won't get committed. When deploying, add the same variables in your host's settings (on Vercel it's Project > Settings > Environment Variables).

## Project structure

```
src/
  app/          pages (input, processing, result, dashboard, authorities, chatbot) and API routes
  components/   UI components
  lib/          AI services, database client, helpers
  locales/      UI translations
prisma/         database schema
scripts/        seed and accuracy-check scripts
```

## Author

Neeti Soni, [GitHub](https://github.com/neetii-git)
