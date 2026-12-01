# Smart Study Planner

[![Check project](https://github.com/kley9903/smart-study-planner-g8/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/kley9903/smart-study-planner-g8/actions/workflows/check.yml)

A web prototype that turns course outlines and deadlines into a seven-day study plan. The AI drafts; nothing is scheduled until the student confirms it.

**[Open the live demo](https://smart-study-planner-g8.pages.dev)** · English / 繁體中文 · no account needed

HKUST AISC group project (Group 8), Oct–Nov 2026. Built with AI assistance; see [Who did what](#who-did-what).

> 組員請看：[改檔指南](docs/editing-guide.md) · [交件步驟](CONTRIBUTING.md) · [程式碼地圖](docs/code-map.md)

![Week view in the guided tour: solid blocks are confirmed, dashed blocks are suggestions waiting for confirmation](docs/images/week.png)

## What it does

- **Reads course material.** Paste text or add a PDF, Word file or screenshot. The app extracts assignments, exams, dates and weights, and lists what is missing for the student to fill in.
- **Suggests study plans.** It offers several schedules that respect deadlines, busy times, sleep and a daily study limit. When there is not enough time, it shows the shortfall.
- **Takes changes in chat.** For example, "I have tutoring on Saturday from 2 to 5 pm" becomes a suggested busy time on the timetable.
- **Imports a Canvas calendar.** The `.ics` file is read in the browser and is not uploaded.
- **Tracks the work.** Month view, task steps, a focus timer and progress reports.

The screenshot shows the guided tour, which uses made-up data and pre-written AI replies.

## Try it in two minutes

1. **Take the tour** walks through the interface with the sample data.
2. **Get started** opens your own plan. This mode calls the real AI.
3. Open **Syllabus**, add a course, and paste this:

   ```text
   LANG1402 English for University Studies. Quiz 1 (10%) on 12 February 2027, 10:30 in class.
   Essay 1 (20%) due 20 February 2027, 23:59. Group presentation (25%), date to be announced.
   ```

Please do not paste private material: text and files you submit to the AI are sent to Dify.

## How it works

```mermaid
flowchart LR
  UI["Browser app<br/>JavaScript, HTML, CSS"] <--> LS[("localStorage<br/>IndexedDB")]
  ICS["Canvas .ics file"] --> UI
  UI -->|/api/syllabus| F1["Cloudflare Pages Functions<br/>hold the API keys"]
  UI -->|/api/plan| F1
  UI -->|/api/chat| F1
  F1 --> D1["Dify: syllabus extraction"]
  F1 --> D2["Dify: scheduling<br/>LLM + Python code nodes"]
  F1 --> D3["Dify: assistant"]
```

| Part | Where | Notes |
|---|---|---|
| Interface and state | [`dist/`](dist) | Plain JavaScript modules. No framework, no build step, no npm dependencies; `dist/` is the source. |
| Suggestions | [`dist/js/proposal.js`](dist/js/proposal.js) | Every kind of change is previewed, described and applied from one module. |
| Stale responses | [`dist/js/ai-requests.js`](dist/js/ai-requests.js) | If the student switches plan while the AI is working, the late answer is discarded. |
| AI relays | [`functions/api/`](functions/api) | Three server-side endpoints. They check the input and keep the Dify keys out of the browser. |
| Scheduling | Dify workflow | The LLM picks preferences; Python computes capacity and places the sessions. The workflows and their Python code are not in this repository yet. |
| Checks | [`scripts/`](scripts) | Ten Node scripts, run by GitHub Actions on pushes and pull requests. |

## Run it locally

Needs Node.js 22 or newer. There is nothing to install.

```sh
npm start        # http://localhost:5173
npm run check    # all automated checks
```

The interface and the tour work without keys. The AI features need `DIFY_API_KEY`, `DIFY_PLAN_KEY` and `DIFY_CHAT_KEY`, with matching Dify workflows; see [deployment notes](docs/deployment.md) (Chinese).

## Limits

- This is a prototype. There are no accounts, database, cross-device sync or reminders; plans stay in the browser.
- AI extraction and time estimates can be wrong, so the student reviews them first.
- The public AI endpoints share one Dify quota and may stop working when it runs out.
- Adding a Canvas calendar is manual; there is no live connection to Canvas.

## Who did what

The code was written mainly by AI tools (Claude Code and Codex). Commit messages credit them as co-authors.

[kley9903](https://github.com/kley9903) started and maintains the project: requirements, interface and workflow feedback, technical decisions, integration, testing and acceptance.

Other members' contributions are added to [CONTRIBUTORS.md](CONTRIBUTORS.md) once confirmed.

## More documentation (Chinese)

[Code map](docs/code-map.md) · [Editing guide](docs/editing-guide.md) · [How teammates hand in changes](CONTRIBUTING.md) · [Deployment](docs/deployment.md)
