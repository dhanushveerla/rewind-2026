# RE:WIND 2026

**The hackathon you didn't build.**

You will receive a project with several problems. Your job is to find the problems, fix them, and explain what you changed. You can participate as a team or individually.

## 1. Download your assigned project

Download only the track assigned by the organizers. Extract the ZIP and open the folder.

| Track | Project | Download |
|---|---|---|
| 01 | VaultDesk – account security | [Download ZIP](./01-vaultdesk-starter.zip) |
| 02 | TaskFlow – task board | [Download ZIP](./02-taskflow-starter.zip) |
| 03 | PayoutPilot – payments | [Download ZIP](./03-payoutpilot-starter.zip) |
| 04 | OpsPulse – log dashboard | [Download ZIP](./04-opspulse-starter.zip) |

Read `START_HERE.md` inside your folder for the task, website address and track rules.

## 2. Run the project

You need Node.js 18 or newer, Git, and a browser. Open a terminal in the extracted project folder and run:

```sh
npm install
npm start
```

Open the localhost address shown in your terminal. Try the app, find one problem at a time, fix its cause and test it again.

## 3. Submit through GitHub

One private GitHub repository per team or solo participant. Name it `rewind-<team-name>` (use your own name if solo). If organizers assign you a repository, use that instead.

1. Create an empty private repository on GitHub. Do not upload your solution to this download repository or make it public.
2. Put the extracted project files directly at the root of your own repository (not inside another folder).
3. If you are starting now, push the original starter first. Then save your changes with regular commits and pushes. You can use GitHub Desktop or the terminal.
4. Give the organizer account **dhanushveerla** access to the private repository and share its link through the submission channel announced at the event. Do not share passwords or access tokens.

For a new empty repository, run these commands in your project folder (replace the URL with your own repo URL):

```sh
git init -b main
git add .
git commit -m "Initial starter"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

When you're finished:

```sh
git add .
git commit -m "Final fixes and report"
git push
git tag -a final -m "submission"
git push origin final
```

If there is nothing left to commit, just push and create the final tag. Submit before the deadline announced by the organizers. If the tag is missing, the organizers use the last verified submission on main before the deadline. Do not force-push or move the final tag.

## 4. What to submit

- The fixed project, which should run using the two commands above.
- `REPORT.md` — one short entry for each bug you fixed:
  - Problem: what went wrong?
  - Cause: which file and line caused it, and why?
  - Fix: what did you change?
  - Proof: how did you check that it works now?
- `tests/` — one test per fix, showing it fails before your fix and passes after it. Set up `npm test` to run all your tests.

## 5. Rules

- AI tools are allowed, but you must understand and explain your own work.
- Do not change starter data, specification files or the challenge instructions. For your own testing, temporary sample data is fine; don't submit changed seed data.
- Do not remove features, hard-code results or share solutions with another team.
- Do not upload `node_modules`, generated data, secrets or passwords.
- Test only your assigned project on your own machine.

**Evaluation:** AI checks your submitted code, whether bugs are actually fixed, whether existing features still work and whether your tests prove the fixes. Judges then assess your approach, problem understanding, report and ability to explain the changes.
