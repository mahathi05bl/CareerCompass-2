# Career Compass 🧭

A personalized career roadmap generator. Tell it your study background,
interests, skills, and target role, and it drafts a complete plan: learning
phases with timelines, certifications worth pursuing, interview prep,
salary insights for your region, and — if you upload your resume — a
readiness score showing how well it matches your target role.

## Features

- **Two-step flow** — a landing screen, then a single form to fill in your details
- **AI-generated roadmap** — powered by the free Groq API (Llama 3.3 70B)
- **Resume readiness check** — upload a `.pdf`, `.docx`, or `.txt` resume and
  get a percentage match against your target role, plus matched/missing skills
- **Certifications, interview prep, and salary bands**, all tailored to your input
- **Fully self-contained** — one HTML file, no build step, no backend
- **Graceful fallback** — if the AI request fails for any reason, a sample
  roadmap is shown instead of a blank screen, along with the actual error
  so it's easy to debug

## Tech stack

Plain HTML, CSS, and JavaScript. No frameworks, no build tools. Resume
parsing uses [pdf.js](https://mozilla.github.io/pdf.js/) and
[mammoth.js](https://github.com/mwilliamson/mammoth.js) (loaded from CDN).
AI generation calls the [Groq API](https://console.groq.com) directly from
the browser.

## Setup

1. Clone or download this repository.
2. Get a free Groq API key (no credit card required):
   - Go to [console.groq.com](https://console.groq.com)
   - Sign up, click **API Keys** → **Create API Key**
   - Copy the key
3. Open `CareerCompass.html` in a text editor and find this line near the top:
   ```js
   window.GROQ_API_KEY = "PASTE_YOUR_FREE_GROQ_KEY_HERE";
   ```
   Replace the placeholder with your real key.
4. Open `CareerCompass.html` in any browser. That's it — no server, no
   install step.

## ⚠️ Security note

This is a client-side project built for learning/demo purposes. The API key
lives directly in the HTML file and is used from the browser. That means:

- **Never commit your real key to a public repository.** Keep the
  placeholder text in any version you push to GitHub, and only add your
  real key in a local copy you don't commit.
- Don't deploy this publicly (e.g. GitHub Pages) with a real key inside it
  — it would be visible to anyone who views the page source.
- For a production app, the API call should go through a backend server so
  the key never reaches the browser.

## License

MIT
