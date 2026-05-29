# SARGVISION Website — Intern Workspace

> **New to coding? That's fine.** This guide assumes you have never used a terminal, Git, or a website framework before. Follow it top to bottom. If you get stuck, message your mentor — asking is expected.

This is a **safe, separate workspace** for an intern to work on a SARGVISION website task. You push your work here so your mentor can review it. You do **not** need access to the main company website code — everything you need is in this repo.

SARGVISION is building "the Agentic Universe." Your task supports the public website at **sargvision.com**.

---

## ⬛ YOUR TASK (mentor fills this in)

> **Mentor:** replace this box with the exact task before sharing the repo.
>
> - **What to build/change:** _e.g. a new "Careers" page, fix the mobile layout, add a contact form…_
> - **Which page(s)/section(s):** _…_
> - **Design reference (if any):** _link to Figma / screenshot / the live page_
> - **Tech stack to use:** _e.g. plain HTML/CSS, or Next.js + Tailwind (ask your mentor)_
> - **Definition of done:** _what it must do/look like to be accepted_

Until this box is filled in, ask your mentor what exactly to build.

---

## Contents
1. What you are doing (big picture)
2. Set up your computer (one time)
3. Get this repo onto your computer
4. Do the work and see it in your browser
5. How to save and submit your work (Git)
6. What you must hand in (deliverables + timeline)
7. When something goes wrong
8. Rules you must follow

---

## 1. What you are doing
You will build or change part of the SARGVISION website on your own laptop, see it in your browser, and then **push** it to this repo so your mentor can review it. Small steps, tested often.

---

## 2. Set up your computer (do this once)
You need **3 free programs**: a code editor, Git, and (if your task uses a framework) Node.js.

### VS Code (to write the code)
- Download from https://code.visualstudio.com and install. This is where you edit files.

### Git (to save and upload your work)
- Download from https://git-scm.com/downloads and install (Next → Next on Windows).
- Check it worked: open a terminal and type `git --version`. You should see a number.

### A terminal (where you type commands)
- **Windows:** press Start, type **"PowerShell"**, open it.
- **Mac:** press Cmd+Space, type **"Terminal"**, open it.

### Node.js (only if your task uses a framework like Next.js — ask your mentor)
- Download the green **"LTS"** button from https://nodejs.org and install.
- Check: type `node -v`. You should see a number like `v20.x`.

---

## 3. Get this repo onto your computer
Your mentor will give you this repo's link. In your terminal, type (replace the link):
```bash
git clone <the-repo-link-your-mentor-gives-you>
cd sargvision-website-intern
```
If your task uses Node.js, also run:
```bash
npm install
```

---

## 4. Do the work and see it in your browser

### If your task is plain HTML/CSS
- Open the project folder in VS Code, edit the `.html` / `.css` files.
- Double-click the `.html` file to open it in your browser, or use the VS Code "Live Server" extension to auto-refresh.

### If your task uses Next.js (or similar)
```bash
npm run dev
```
Then open the address it prints (usually http://localhost:3000) in your browser. The page updates as you save.

Make one small change, save, look at the browser. Then the next change. Small steps are easier to fix.

---

## 5. How to save and submit your work (Git)
Whenever something works, run these 3 commands:
```bash
git add .
git commit -m "short note about what you changed"
git push
```
- `git add .` — picks up your changes.
- `git commit -m "..."` — saves them with a short message (e.g. `"added careers page heading"`).
- `git push` — uploads them so your mentor can review.

Do this at least at the end of every working session. **This is how you "report" your work** — once you push, your mentor sees it on GitHub.

---

## 6. What you must hand in (deliverables)

| # | Deliverable | How it is checked |
|---|---|---|
| 1 | The task built/changed as described in the TASK box | Pushed to this repo |
| 2 | It looks correct on a phone-size screen too | A screenshot at narrow width in `docs/` |
| 3 | A screenshot (or short screen recording) of the finished result | Saved in `docs/` |
| 4 | A short report | `docs/NOTES.md`: what you built, what's left, anything you got stuck on |

**Quality bar for every upload:** the page opens without errors and looks like the design reference.

**Timeline — 1 to 2 weeks total** (your mentor confirms exact dates):
- **Days 1–2:** computer set up, repo cloned, page opening in your browser.
- **Days 3–6:** the task built.
- **Days 7–8:** mobile check, screenshots, report.
- **By end of week 2:** all deliverables pushed.

**Check in with your mentor every 2–3 days** and reply to review comments within about 1 working day.

---

## 7. When something goes wrong

| Problem | Likely fix |
|---|---|
| `command not found: git` / `node` | Not installed, or terminal not restarted. Re-do Section 2 and open a new terminal. |
| `npm run dev` says port in use | Another copy is running. Close other terminals or restart your computer. |
| Page looks broken after an edit | Undo your last change in VS Code (Ctrl+Z / Cmd+Z) and try again in smaller steps. |
| `git push` asks for login | Sign in to GitHub when prompted. Ask your mentor if you don't have access yet. |

Still stuck? **Message your mentor** with what you typed and the exact error text (copy-paste it).

---

## 8. Rules you must follow
- **Work only in this repo.** Do not ask for the private company website code; everything for your task lives here.
- **Do not commit passwords or keys.** The `.gitignore` already ignores `.env` files — leave it that way.
- **Match SARGVISION's look.** Keep it clean and professional, matching sargvision.com.
- **Ask early.** A 5-minute question beats a 2-day struggle.

---

### Notes for the mentor
- This repo is intentionally framework-agnostic. If the task is a Next.js page, scaffold it (`npx create-next-app`) or copy the relevant starter before handing over.
- Add the intern as a collaborator: GitHub → repo **Settings → Collaborators**. (Repo is public, so they can also fork + open a pull request without write access.)
