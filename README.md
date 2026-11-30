# Claude Project Tutor Kit

Learn by building: a starter kit for Claude Projects.

A way to learn a technical skill and finish a real project at the same time, with Claude as a tutor that remembers where you left off.

I used it to build [Adoption Radar](https://github.com/somyasurmai/AI-Adoption-Radar), an MCP server with evals, in six sessions. This kit is the method without my content: blank templates you fill in for your own project.

## How it works

Three files hold everything Claude needs to know between chats:

| File | What it holds | Who writes it |
|---|---|---|
| `ABOUT_ME.md` | Your background, level, and real work examples Claude can use for analogies | You, once |
| `PROGRESS.md` | The goal, deadline, session plan, decisions and next step | Claude, at each wrap-up |
| `LEARNING.md` | Each concept in plain words, plus the quiz questions you got wrong | Claude, at each wrap-up |

The project instructions tell Claude to read all three at the start of every chat. So each new chat knows the plan, what was decided and why, and what you already understand.

Every session follows the same loop:

1. **Teach** one concept briefly, using an example from your own work.
2. **Predict:** you say what you think will happen before running anything.
3. **Type:** you write the key lines yourself. Claude explains, but does not paste the whole solution.
4. **Run and explain:** you paste the output back, and Claude explains what happened, especially where your prediction missed.
5. **Quiz:** two interview-style questions at the end.
6. **Wrap up:** Claude updates `PROGRESS.md` and `LEARNING.md`.

The misses are the point. A wrong prediction shows exactly what you had not understood yet, and `LEARNING.md` keeps it.

## Set it up

1. **Get the kit.** Copy the five files from this page. `PROJECT_INSTRUCTIONS.md` is the one to start with.
2. **Plan it in a separate chat.** Open a normal Claude chat and paste in the three templates (`ABOUT_ME.md`, `PROGRESS.md`, `LEARNING.md`). Say what you want to learn, what you want to build and by when, and ask Claude to interview you and fill them in. Decide your must-haves and cut order up front, and check every fact Claude writes about you: only real facts go in `ABOUT_ME.md`. I did this with a larger model, before creating the Project.
3. **Create a Claude Project.** Paste `PROJECT_INSTRUCTIONS.md` into the project instructions and replace everything in `<angle brackets>`. Then add your three files. **On a free plan,** upload them to the Project and copy Claude's updated versions back by hand after each "wrap up". **It is much smoother with a connected folder** (the Claude desktop app's Cowork or Code, which are on paid plans), because Claude then reads and updates the files itself. That is how I ran it, and it is what made every new chat start exactly where the last one stopped.
4. **Run one session per chat.** Start each new chat with "start session N". End it with "wrap up".

## Tips from using it

- **One session per chat.** A fresh chat that reads the files is cleaner than one very long chat.
- **Name your must-haves and your cut order up front**, so a slipping schedule leads to a decision, not panic.
- **Ask Claude to check its own claims against the files or the output**, not memory. Mine caught several of its own over-claims this way.
- **Write down why, not only what.** "Threshold 3.0, not rounding, because 2.67 would round to 3" is what you will need in an interview.
- **Keep personal files private.** Add `ABOUT_ME.md`, `PROGRESS.md` and `LEARNING.md` to `.gitignore` if your project repo will be public.
- **What I used (Nov 2026).** A Claude Project with a connected folder in the Claude desktop app. I ran the build sessions on Claude Sonnet 5.5 and switched to Claude Opus 5.5 for planning (what to learn, what to build, the session list) and whenever I wanted more brainstorming power. Model names change, so treat this as what worked for me, not a requirement.

## What this is and is not

It is the routine I used for one project, shared so you can try it. It is not a tested teaching method: one person, six sessions. Adapt it.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): copy and adapt freely, with credit to Surmai Somya and a link back to this repo.
