# 🤖 OptiSense AI

<div align="center">
  <img src="https://img.shields.io/badge/Next.js-15.3.4-black?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
</div>

<div align="center">
  <h3> <a target="_blank" href="https://optisense.nileshrana.tech">🌐 optisense.nileshrana.tech</a></h3>
  <p><em>Your Personal AI Companions to Simplify Your Tasks</em></p>
</div>

## ✨ Features

- 🤖 **50+ Pre-built AI Assistants** - Code Writer, Email Writer, Personal Tutor, Fitness Coach, and more
- 🎨 **Custom Assistant Creation** - Build your own AI assistants with personalized instructions
- 💬 **Real-time Chat Interface** - Smooth chat experience with Google Gemini AI
- 🌓 **Dark/Light Mode** - Beautiful responsive UI for all devices
- 💳 **Payment Integration** - Razorpay payment system for Pro subscriptions
- 🔒 **Secure Authentication** - Clerk-powered auth with social logins

## 🛠 Tech Stack

- **Frontend**: Next.js 15, TypeScript, Tailwind CSS, Shadcn/ui
- **Backend**: Next.js API Routes, Prisma ORM, MongoDB
- **AI**: Google Gemini 2.5 (Pro & Flash models)
- **Auth**: Clerk Authentication
- **Payment**: Razorpay API
- **Deployment**: Vercel

## 🏗 Application Architecture

OptiSense AI is a Next.js App Router application. Its pages and reusable React components provide the landing page, assistant catalog, dashboard, and chat interface. The dashboard uses React context for user, assistant, and model state. Next.js API routes handle chat requests, assistant and user data, feedback, and Razorpay payments. Prisma connects the API layer to MongoDB, while the Gemini client sends prompts to Google's generative AI service. Clerk provides authentication.

## ▶️ Demo

Try the deployed application at [optisense.nileshrana.tech](https://optisense.nileshrana.tech):

1. Sign in with Clerk.
2. Choose one of the built-in assistants or create a personalized assistant.
3. Open a chat and send a prompt to try the Gemini-powered conversation.
4. Visit the dashboard to manage assistants and account settings.

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- MongoDB Atlas account
- Clerk account
- Google AI Studio API key
- Razorpay account (optional, for payments)

### Installation

```bash
# Clone repository
git clone https://github.com/nileshXrana/OptiSense-AI.git
cd OptiSense-AI

# Install dependencies
npm install

# Create a .env file and add the variables listed below

# Setup database
npx prisma generate
npx prisma db push

# Run development server
npm run dev
```

### Environment Variables

Add the required values to a `.env` file in the project root. Get the Clerk keys from your Clerk application and the Gemini key from Google AI Studio.

```env
# Database
DATABASE_URL="mongodb+srv://<user>:<password>@<cluster>/<database>"

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_..."
CLERK_SECRET_KEY="sk_test_..."

# Google Gemini AI
GEMINI_API_KEY="your_google_ai_studio_api_key"

# Razorpay (optional; required only for payment features)
NEXT_PUBLIC_RAZORPAY_KEY_ID="your_razorpay_key_id"
RAZORPAY_KEY_ID="your_razorpay_key_id"
RAZORPAY_KEY_SECRET="your_razorpay_key_secret"
```

Keep secret keys out of source control. The `NEXT_PUBLIC_` Razorpay key is exposed to the browser; do not put secret values in `NEXT_PUBLIC_` variables.

## Project Structure

```
app/
├── (main)/               # Main app pages, including the dashboard and chat
├── api/                  # Chat, user, assistant, feedback, and payment routes
├── signin/               # Authentication page
├── layout.tsx            # Root layout and metadata
├── sitemap.ts            # Dynamic sitemap generation
├── robots.ts             # robots.txt generation
└── page.tsx              # Landing page

components/               # Reusable UI components
context/                  # React Context for user, assistant, and model state
lib/
├── geminiClient.ts      # Google Gemini AI client
├── prisma.ts            # Database client
├── seo.ts               # SEO helpers & metadata generators
└── utils.ts             # Utility functions
prisma/                   # MongoDB models and Prisma schema
public/                   # Assistant artwork, icons, and static assets
```

## 🤖 AI Development Experience — CodeZero (Code0)

I used CodeZero as an AI engineering workspace to understand the repository before making changes. Its repository graph helped me trace related code, its visual Git client let me review local diffs, and its coding agents had project context while planning updates.

Some specific ways I used CodeZero during development:

- **Traced data and request flows:** Mapped the Prisma user and custom-assistant models to the relevant API routes. I also followed chat history from the dashboard's in-memory state to the `/api/chat` request; chat history is sent with the request rather than stored in a Prisma model.
- **Planned Gemini prompt changes:** Explored the chat handler and assistant instructions before planning changes to how prompts and conversation history are sent to Gemini.
- **Switched models and agents:** Used a free OpenRouter model for codebase exploration, type checks, and planning, then switched to a local coding-agent CLI for multi-file edits while keeping the thread context.
- **Reviewed diffs:** Used CodeZero's visual Git client to inspect changes across components, API routes, and Prisma queries before committing.
- **Kept credentials local:** Kept `.env` and Gemini credentials on my machine, used an OpenRouter key from the system keychain, and left existing CLI credentials unchanged.

## 📞 Contact

**Nilesh Rana**

- 🌐 [Portfolio](https://nileshrana.tech)
- 💼 [LinkedIn](https://linkedin.com/in/nileshxrana)
- 🐙 [GitHub](https://github.com/nileshxrana)

---

<div align="center">
  <p><strong>⭐ Star this repo if you find it helpful🙏</strong></p>
  <p><em>Built with ❤️ by nileshxrana</em></p>
</div>
