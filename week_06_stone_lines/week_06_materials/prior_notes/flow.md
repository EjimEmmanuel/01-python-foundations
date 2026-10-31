# Week 6 — Simple Project Roadmap
## Decision-Making and Rule-Based AI

### What is the goal?

This week, you will improve your Stone Lines game by implementing computer decision-making strategies.

You will complete five decision functions, testing each one before moving to the next. You must understand and explain your code rather than copy a complete solution.

**Important:** Do not skip tasks, implement everything at once, or move to the next task before receiving the required teacher approval.

## Stage 1: Prepare and study

**Step 1 — Set up Git**

Read `GIT_WORKFLOW.md` and follow its instructions for creating or switching to the correct branch.

**Step 2 — Begin the readings**

Open `01_READINGS/READING_MAP.md`.

Then study Chapters 1 and 2. Take notes, answer the questions, and practise explaining the ideas in your own words.

You do not need to finish all seven chapters before starting the project.

## Stage 2: Understand the existing code

**Step 3 — Attend the teacher kickoff**

With your teacher's guidance, open these three files:

- `03_PROJECT/PROJECT_GUIDE.md`
- `03_PROJECT/PROJECT_OVERVIEW.md`
- `03_PROJECT/IMPLEMENTATION_RULES.md`

Understand what you must build, the order of the tasks, and the rules your code must follow.

**Step 4 — Complete Task 00**

Task 00 is for understanding the existing application, not implementing AI strategies.

Follow this order:

1. Read the Week 6 root `README.md`.
2. Read `04_CODEBASE_GUIDES/CODEBASE_CHANGES.md`.
3. Read `04_CODEBASE_GUIDES/ARCHITECTURE_AND_API.md`.
4. Use `04_CODEBASE_GUIDES/VERIFICATION.md` to check the existing application and run the baseline tests.

Make sure you understand how the existing game works before changing anything.

## Stage 3: Complete the five AI strategies

For every task, follow this cycle:

**Read the required chapters → understand the task → implement only that task → run its tests → explain your solution → obtain teacher approval.**

### Task 01 — Random chooser

Read Chapters 2 and 3.

Implement a strategy that chooses a legal action randomly, following the task's requirements.

Run Gate 1 tests and obtain teacher approval.

### Task 02 — Immediate win

Read Chapter 4.

Implement the strategy that checks whether the computer can win immediately and chooses the winning action when available.

Run Gate 2 tests and obtain teacher approval.

### Task 03 — Immediate defence

Read Chapter 4.

Implement the strategy that recognises an immediate threat from the opponent and responds appropriately.

Run Gate 3 tests and obtain teacher approval.

### Task 04 — Heuristic score

Read Chapter 5.

Implement the required scoring approach to evaluate and compare possible actions.

Run Gate 4 tests and obtain teacher approval.

### Task 05 — Combined priority strategy

Read Chapters 1 and 4–7.

Combine the previous strategies according to the exact priority rules in `IMPLEMENTATION_RULES.md`.

Review the full `02_PRACTICE/KNOWLEDGE_CHECK.md` and run all five gate test files.

Obtain teacher approval before proceeding.

### Task 06 — Final verification

Demonstrate that the application works as required.

Complete your own tests, update the root `README.md`, and check your Git history. Follow the final acceptance checklist and obtain final teacher approval.

Finally, complete `05_ASSESSMENT/REFLECTION.md` to explain what you learned and built.

## Stage 4: Know which files you may change

Follow these restrictions throughout the project.

**Your main implementation file:**
- `stone_lines/computer.py` — implement the five required strategies and specified helper.

**Your own tests:**
- Add `tests/test_computer.py` for your tests.

**Files you must not modify:**
- `main.py`
- `stone_lines/app.py`
- `stone_lines/game.py`
- `stone_lines/player.py`
- `stone_lines/constants.py`
- `stone_lines/ui.py`
- `stone_lines/storage.py`
- The existing supplied tests.
- The files inside `challenge_tests/`.

Also leave `requirements.txt`, `pytest.ini`, `.gitignore`, and `data/statistics.json` unchanged. Update the root `README.md` only at Task 06.

The strategy implementation must follow the supplied project rules and the existing code's interfaces.

## Stage 5: Running tests

Run commands from the root of `week_06_stone_lines/`, with your project environment prepared.

Each task ends with a test gate and a teacher checkpoint. Stop for sign-off before moving to the next task. Finish by updating the project README and completing the reflection in [`../05_ASSESSMENT/REFLECTION.md`](../05_ASSESSMENT/REFLECTION.md).

To run the baseline tests:

```bash
python -m pytest -q
```

After Task 01, run:

```bash
python -m pytest -q challenge_tests/test_gate1_random.py
```

For Tasks 02–05, use the corresponding gate-test command written in that task's instructions. At Task 05, run all five gate test files as required.

Do not edit the supplied gate tests to make your code pass.

## Final reminders

- Work on one task at a time.
- Study the required material before implementing each task.
- Ask your teacher for a hint when you get stuck.
- Test your own code and explain how it works.
- Obtain the required approval before moving forward.
- Do not implement future-state search or add Week 7 features.



Each task ends with a test gate and a teacher checkpoint. Stop for sign-off before moving to the next task. Finish by updating the project README and completing the reflection in [`../05_ASSESSMENT/REFLECTION.md`](../05_ASSESSMENT/REFLECTION.md).



1. [`PROJECT_OVERVIEW.md`](PROJECT_OVERVIEW.md) — the required result and project boundaries.
2. [`IMPLEMENTATION_RULES.md`](IMPLEMENTATION_RULES.md) — exact action formats, strategy priorities, scoring, and tie-break rules.
3. [`TASK_00_ORIENTATION.md`](TASK_00_ORIENTATION.md) — understand the prepared codebase and run its baseline checks before coding.
4. [`TASK_01_RANDOM.md`](TASK_01_RANDOM.md) through [`TASK_06_RELEASE.md`](TASK_06_RELEASE.md) — complete one task at a time, in order.
5. [`FINAL_ACCEPTANCE_CHECKLIST.md`](FINAL_ACCEPTANCE_CHECKLIST.md) — use it for the final demonstration.
