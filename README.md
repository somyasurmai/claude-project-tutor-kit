# Claude Project Tutor Kit

Learn by building: a starter kit for Claude Projects.

A way to learn a skill and finish a real project at the same time, with Claude as a tutor that remembers where you left off.

I used it to build [Adoption Radar](https://github.com/somyasurmai/AI-Adoption-Radar), an MCP server with evals, in a setup session plus six sessions. This kit is the method without my content: blank templates you fill in for your own project. It works for code and for other topics (a language, statistics, a certification): you change the topic, the deadline and the end product. The number of sessions is up to you: it comes out of the planning with Claude and depends on your topic.

## How it works

Three files hold everything Claude needs to know between chats:

| File | What it holds | Who writes it |
|---|---|---|
| `ABOUT_ME.md` | Your background, level, and real work examples Claude can use for analogies | Claude interviews you and fills it in at the start; you check every fact |
| `PROGRESS.md` | The goal, deadline, session plan, decisions and next step | Planned with Claude at the start, then updated by Claude at each wrap-up |
| `LEARNING.md` | Each concept in plain words, predictions that missed, and the quiz questions you got wrong | Claude, at each wrap-up |

The project instructions tell Claude to read all three at the start of every chat. So each new chat knows the plan, what was decided and why, and what you already understand.

Every session follows the same loop:

1. **Teach** one concept briefly, using an example from your own work.
2. **Predict:** you say what you think will happen before trying anything.
3. **Type it:** you do the key step yourself (write the lines, work out the answer, draft the paragraph). Claude explains, but does not hand over the whole solution.
4. **Check and explain:** you show the result (output, answer, draft), and Claude explains what happened, especially where your prediction missed.
5. **Quiz:** two interview-style questions at the end.
6. **Wrap up:** Claude updates `PROGRESS.md` and `LEARNING.md`.

The misses are the point. A wrong prediction shows exactly what you had not understood yet, and `LEARNING.md` keeps it.

## Set it up

1. **Get the kit.** On this page, click the green **Code** button, then **Download ZIP**, and unzip it into a folder on your computer. No Git needed. `PROJECT_INSTRUCTIONS.md` is the file to start with.
2. **Give a chat the folder.** In the Claude desktop app, open a new chat, click **+** in the message box, choose **Add folder** and pick your folder. If you do not see **Add folder**, choose **Upload or add files** and upload the files instead.
3. **Plan it and fill the files.** In that chat, say what you want to learn, what you want to make and by when, and ask Claude to interview you and fill in `ABOUT_ME.md`, `PROGRESS.md` and `LEARNING.md`. Decide your must-haves and cut order up front, and check every fact Claude writes about you: only real facts go in `ABOUT_ME.md`. Pick a model that is good at brainstorming and planning.
4. **Create a Claude Project.** In Claude's **Projects**, create a new project. Under **Instructions**, click **Add** and paste `PROJECT_INSTRUCTIONS.md`: replace everything in `[square brackets]` and delete the optional code line if your project has no code. Under **Context**, click **Add**, then **Link local folder**, and choose your folder. If you do not see **Link local folder**, use **Upload from device** and add the three files, then copy Claude's updated versions back by hand after each "wrap up".
5. **Start session 1.** Open a new chat from inside the project's own box and type "Start session 1". End each session with "wrap up". For the next one, open a new chat in the same project and type "Start session 2".

The linked folder is what made it smooth for me: Claude reads and updates the files itself, so every new chat started exactly where the last one stopped.

## Tips from using it

- **One session per chat.** A fresh chat that reads the files is cleaner than one very long chat.
- **Name your must-haves and your cut order up front**, so a slipping schedule leads to a decision, not panic.
- **Ask Claude to check its own claims against the files or the output**, not memory. Mine caught several of its own over-claims this way.
- **Write down why, not only what.** For example: "Threshold 3.0, not rounding, because 2.67 would round to 3" (from my code project), or "Chose X over Y because..." in any other. It is what you will need in an interview.
- **Keep personal files private.** Add `ABOUT_ME.md`, `PROGRESS.md` and `LEARNING.md` to `.gitignore` if your project repo will be public.
- **What I used (Nov 2026).** A Claude Project with a linked folder in the Claude desktop app. I ran the build sessions on Claude Sonnet 5.5 and switched between Sonnet 5.5 and Claude Opus 5.5 for planning (what to learn, what to build, the session list) and whenever I wanted more brainstorming power. Model names change, so treat this as what worked for me, not a requirement.

## What this is and is not

It is the routine I used for one project, shared so you can try it. It is not a tested teaching method: one person, one project (a setup session plus six sessions, for my topic). Adapt it.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): copy and adapt freely, with credit to Surmai Somya and a link back to this repo.
