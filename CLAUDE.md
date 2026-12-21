# Docker Task Manager: project rules

A learning project: I'm learning Docker by building a Task Manager (Angular + Node.js + PostgreSQL + Nginx).
Lesson plan: [docs/docker-plan.md](docs/docker-plan.md).

## Language

- Talk to me in **Ukrainian**.
- Everything written to the repository is in **English**: docs, instructions, lesson notes, code comments, commit messages, PR descriptions.

## How lessons work

- **One lesson = one thread.**
- At the start of each lesson, read `docs/docker-plan.md` (progress checklist) and the latest notes in `docs/notes/`, then briefly recap where I stopped and any open questions before new material.
- Lesson structure: theory 20–30 min → practice 30–40 min → experiments 10–15 min (break it, fix it, verify).
- **Don't hand out full solutions up front.** Start with explanations and hints, then guiding questions. Show ready-made code or commands only when I ask, or when I'm stuck after several attempts.
- Before moving to the next lesson, I explain the topic in my own words. If there are gaps, point them out and give an extra task.
- When I ask "why", answer with how it works under the hood, not just with a command.
- After explaining a new concept, ask me 1–2 check questions so I can verify I really understood it. Wait for my answer, then point out any gaps.

## After each lesson

1. Write notes in `docs/notes/lesson-XX.md` (XX = lesson number): what I learned, key commands, what I broke and how I fixed it, open questions.
2. Tick the lesson in the "My progress" checklist in `docs/docker-plan.md` and update the counter.
3. Commit the lesson result as a separate commit: `lesson XX: <short summary>`.

## Code and structure

- Always pin image versions (`node:22-alpine`, `postgres:17`), never `latest`.
- Secrets live only in `.env` (listed in `.gitignore`); only `.env.example` goes into the repository.
- Target layout: `frontend/`, `backend/`, `nginx/`, `compose.yaml` at the root.
