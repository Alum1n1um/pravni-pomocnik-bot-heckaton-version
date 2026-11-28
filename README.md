# ePTP Pomočnik

**An AI assistant for State Attorney's Office staff.** Employees ask everyday questions in plain Slovenian (*"How do I reset my IS Feniks password?"*, *"How do I request leave?"*) and get a clear answer from the office's own documents, along with the source it came from.

🏆 **Won the State Attorney's Office challenge at the AI x LAW hackathon.**

![ePTP Pomočnik chat](docs/screenshot.png)
<sub>Screenshot with demo data.</sub>

## What it does

- **Answers questions from internal documents.** It covers IT support, the document management system (IS Feniks), HR, and general organisational questions. Answers are based on the office's own guides and FAQ, not on general internet knowledge.
- **Shows its sources.** Every answer lists the document it came from, so people can check it.
- **Says when it doesn't know.** If the answer isn't in the documents, it says so and suggests the right department (IT, HR, general support, or the Attorney General's office).
- **Hands off to a real person.** With one click, a conversation becomes a support ticket for the right team. Support staff and admins have their own dashboards to answer tickets and manage documents.

## How it works

The office's documents and FAQ are stored in a database. When someone asks a question, the relevant material is given to the language model as context, together with clear rules: answer in Slovenian, cite the source, and admit when the answer isn't there. The reply comes back with its sources and a suggested department, and the app uses these to decide whether to offer a hand-off to support.

## Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui
- **Backend:** Supabase (Postgres, auth, row-level security, edge functions)
- **AI:** Google Gemini, called through a Supabase edge function
- Built during the hackathon with [Lovable](https://lovable.dev)

## Running it locally

```sh
npm install
npm run dev
```

You'll need a Supabase project. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`, then apply the migrations in `supabase/migrations`.
