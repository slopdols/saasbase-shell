# Saasbase — Plain-English Guide

Welcome! This is a starter kit ("shell") for turning your app idea into a real,
working web application hosted on AWS and Vercel. This guide tells you what you
need to know as a human — no deep technical knowledge required.

## The short version

1. Read [setup.md](setup.md) — it walks you through creating your accounts.
2. Run the setup script — it creates your app and puts it online in two
   environments (dev and prod).
3. Tell the AI about your app idea — it writes the requirements, asks for your
   approval, and plans the work.
4. After approval, the plans are implemented step by step.
5. Always make sure the GitHub Actions checks pass before moving on.

## Step 1 — Create your accounts (read setup.md first)

[setup.md](setup.md) is your starting point. It explains, in order, how to
create the three accounts the app needs:

- **GitHub** — where your app's code lives. You do not create the repository
  yourself; setup does that for you.
- **AWS** — the cloud where your backend runs. Follow its steps to enable MFA
  and set a monthly budget alert (alerts warn you; they don't cap costs).
- **Vercel** — the service that hosts your website. You'll create a token that
  setup uses.

## Step 2 — Run setup: your app goes live in dev and prod

Run the setup script from this folder:

- Windows: `./setup.ps1`
- macOS / Linux: `bash ./setup.sh`

Setup asks a few questions (app name, sign-in details) and then does the heavy
lifting. When it finishes, you have your shell deployed in **two environments**:

- **dev** — a protected preview where you can safely test changes.
- **prod** — the public production site your real users will see.

It also launches the **CI/CD checks** for both environments and waits for them
to pass. CI/CD ("continuous integration / continuous deployment") is the
automated quality gate: on **dev**, the full test suite runs on every change so
you know everything works before anything reaches your users.

## Step 3 — Define your app

Once setup succeeds, open
[run-this-prompt-after-setup.md](context/onboarding/run-this-prompt-after-setup.md).
It contains a prompt that asks about your app idea. Paste it into your AI
assistant with a description of what you want to build.

The assistant will:

1. Ask you questions about your app and update the project documents with the
   real product description.
2. Create the **initial plans** for your app.
3. Ask for your **approval** before doing any work.
4. Once you approve, the plans are carried out, one piece at a time.

The plans are your map of what will be built — read them and approve them before
implementation starts.

## Step 4 — Working on your app

### Model recommendation

- Use a **Pro LLM model** for **planning** (requirements, architecture, plans).
- Use a **Flash model** for **implementation** (writing the actual code).

Pro models are better at careful, high-stakes reasoning like planning. Flash
models are fast and cheap, which makes them great for grinding through the
implementation of an already-approved plan.

### Deploying safely

- **Always deploy to dev first.** dev runs the full test suite in CI/CD, so
  problems are caught before they can hurt production.
- When dev is green and you're happy with it, ask the AI to **update main based
  on dev** and push it. Since dev's tests already pass, main gets the same good,
  tested code.

### Making sure the checks pass

- After every deployment, **check that the GitHub Actions runs pass**. A green
  checkmark means the tests and deployment succeeded. If something fails, don't
  ignore it — a failing check means something is wrong.
- If you prefer, you can simply **ask the AI to do the pushes for you and to
  wait for, watch, and fix the GitHub Actions runs on its own**. It can monitor
  the runs and repair failures until everything is green.

## Golden rules

- Read [setup.md](setup.md) first, then run setup.
- Approve plans before implementation.
- Plans with a Pro model, implementation with a Flash model.
- dev first, then promote tested dev code to main.
- GitHub Actions must pass. If you don't want to babysit them, let the AI
  handle the waiting and fixing.
