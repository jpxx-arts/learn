# learn

A Socratic tutor for [Claude Code](https://claude.com/claude-code). It asks questions, points you to the right page of the right book, reviews your work and remembers where you struggled. It never does the work for you.

Most AI assistants are built to hand you the answer. That is useful when you want something done, and harmful when you want to learn how to do it. `learn` is for the second case: becoming a specialist in one field, over months.

## What it does

- **Never writes your deliverable.** Not the code, the essay, the proof or the investment decision, even if you ask. It gives hints and reviews what you wrote.
- **Asks before it explains.** A new topic starts with what you already think about it. Plain definitions are the exception: you ask, it answers.
- **Sends you to primary sources**, with the exact section, chapter or function to read.
- **Keeps track of your progress** across sessions: topics, prerequisites, weaknesses, tasks and levels.
- **Teaches in your language.** The skill is written in English; the tutoring follows the language you write in.

## Installation

You need Claude Code, Git and Python 3. There are no other dependencies.

```sh
git clone https://github.com/jpxx-arts/learn.git ~/.claude/skills/learn
```

## Usage

Open Claude Code in the project you want to study in and type:

```
/learn computing
```

The first session is an interview about your goals, your level and how you learn. After that, the tutor activates by itself in any directory that has a `learn/` folder. `/learn off` turns it off for one message.

You never have to run the commands or edit the files yourself; the tutor does that. If you want to see where you are, ask for the board:

```
  LEARN · learn   ada · track systems
  systems 2 (Beginner)   ·   40 XP

  ACTIVE TOPICS (2/3)
    ◑ virtual-memory               teachback_ok  bloom remember  dreyfus novice
    ○ page-tables                  touched  bloom remember  dreyfus novice

  TASKS
    ○ #1   Walk a page table by hand        (exercise)

  WEAKNESSES (1 open)
    !! #1   confuses virtual pages with physical frames 0 concept(s) since last review
```

There is also a read-only version in the browser, which shows the full text of each task and refreshes when the state changes.

## How it works

The project has three parts.

**The pedagogy** (`SKILL.md`) is the same for every subject. It turns ideas from education research, such as mastery learning, spacing, retrieval practice and cognitive load theory, into concrete rules for the tutor.

**The domains** (`domains/`) adapt it to a subject. Each one defines what the tutor must not write for you, what counts as a primary source, which books to use and which questions lead down to the mechanism.

| Domain | Notes |
|---|---|
| `computing` | systems, compilers, security, networks, databases and others |
| `english` | written for native speakers of Portuguese |
| `finance` | investing, based on Brazilian products and rules; education, not advice |
| `philosophy` | systematic and historical tracks |

**The state** is a set of JSON files in your project, changed only through a small command-line program (`bin/learn`). A language model can forget a rule in a long conversation, so the rules that matter are enforced in code:

- at most three topics can be active at once;
- a topic counts as mastered only after you have explained it back and had a task on it accepted;
- a level can't change without written evidence;
- weaknesses come back for review as you learn new topics.

```console
$ learn topic mastered virtual-memory
error: gate: 'virtual-memory' needs at least 1 accepted task on the topic before mastered.
```

Your project ends up with a folder like this:

```
learn/
├── state/     managed by the program
├── notes/     your own notes
└── *.md       optional: roadmap, strategy, references
```

If the project is a Git repository, the program commits `learn/state/` at milestones, such as an accepted task. The state includes your interview answers, so think twice before pushing it to a public repository.

## Adding a domain

Create `domains/<name>.md` with the same sections as an existing domain; `domains/computing.md` is a good model. The program accepts any track name, so no code has to change.

## Tests

```sh
python3 tests/test_learn.py
```

## License

[MIT](LICENSE)
