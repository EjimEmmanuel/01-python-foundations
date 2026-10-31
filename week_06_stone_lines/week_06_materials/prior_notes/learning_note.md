## PROJECT PROCEDURES
1. Set up Git correctly

Read GIT_WORKFLOW.md to understand the required branch setup. A branch is a separate line of development in Git. Follow the instructions there rather than guessing which branch to create or switch to.

2. Understand the reading path:
Open START_HERE.md, followed by 01_READINGS/READING_MAP.md. Then study Chapters 1 and 2.

3. check your understanding:
Work through the related examples and questions in 02_PRACTICE/. When a concept isn't clear, revisit the corresponding reading.

4. Start Task 00:
After the initial reading and teacher kickoff, read PROJECT_OVERVIEW.md, PROJECT_GUIDE.md, and IMPLEMENTATION_RULES.md as directed. Inspect the prepared application's README, then follow the codebase guides.

5. Complete one task at a time:
Work through Task 00, then Task 01, and continue in order through Task 06. Read additional chapters when needed. Explain your approach and obtain the required teacher checkpoint before proceeding.

6. Verify and reflect:
Use the knowledge check as instructed, consult the verification guide, complete the final acceptance checklist, demonstrate your work, and finish 05_ASSESSMENT/REFLECTION.md.


## 

**Firm rule:** Only `game.py` decides whether an action is legal or updates the board. A strategy function may inspect a game and return an action. It must not prompt, print, write statistics or directly mutate the board.

## 2. Board indexes and action data
# Stage B — Read alongside the project

5. Before each task, read its **Required reading** chapters and explain the relevant ideas. Task 01 calls for Chapters 2–3; Tasks 02–03 call for Chapter 4; Task 04 calls for Chapter 5; Task 05 calls for Chapters 1 and 4–7.

## Help and integrity
If you get stuck: re-read the relevant chapter; inspect the specified function's API; trace one board on paper; write a failing test; then ask the teacher for a hint. Do not copy the complete reference solution from another person or ask AI to write the whole function. Explain your own submitted code.   
 


## GIT WORKFLOW

Commit each completed task and push the same branch:

```bash
git add stone_lines/computer.py
git commit -m "feat: add random legal move strategy"
git push origin main
```

Commands : git commit -m "feat: add random legal move strategy"
"commit"	Create a checkpoint in your local repository's history.
"-m"	Supply a message describing the checkpoint.
"feat": add random legal move strategy"	Explain what the change accomplishes.
The message is for humans reading your project's history.
- feat: usually indicates a new feature.
- fix: usually indicates a bug fix.
- docs: usually indicates documentation changes.
- refactor: usually indicates restructuring code without changing its intended behaviour.
- test: usually indicates adding or improving tests.

## Reading Map

**Suggested rhythm:** Start with Chapters 1–2; read Chapters 2–3 for Task 01, Chapter 4 for Tasks 02–03, Chapter 5 for Task 04, then Chapters 1 and 4–7 for Task 05. This order lets you learn the ideas near the point where you use them. Move at the pace needed for understanding and revisit earlier chapters when useful.


Work through `../02_PRACTICE/PREPROJECT_WORKED_EXAMPLES.md` and `../02_PRACTICE/KNOWLEDGE_CHECK.md` as practice while reading. Review the full knowledge check with your teacher before Tasks 05–06; use missed or unclear answers to choose which chapters to revisit. It is a learning checkpoint, not a gate that requires all seven readings before Task 00 or Task 01.

### How to study a chapter
1. Read the goals and explain any unfamiliar words.
2. Predict the output of each example before executing it.
3. Write out a short explanation in your own words.
4. Complete the chapter's checks on paper/in your notebook.
5. Explain one idea aloud using an example outside Stone Lines.

## project checkout.
Each task ends with a test gate and a teacher checkpoint. Stop for sign-off before moving to the next task. Finish by updating the project README and completing the reflection in [`../05_ASSESSMENT/REFLECTION.md`](../05_ASSESSMENT/REFLECTION.md).
##

## CHAPTER ONE (1) WEEK - 06 - READINGS [DECISIONS]

**condition**: An expression that evaluates to True or False to determine whether a rule applies.

**decision**: The choices a program makes after evaluating one or more conditions.

**action**: The operation carried out as a result of a decision.

**strategy**: An organised procedure or set of rules for selecting actions.

**priority** : The order of importance given to rules when multiple conditions may apply.

**fallback**: An alternative option used when preferred options are unavailable or no earlier rule applies

**Though they all connects**

- Condition
Is a winning move available?

- Decision
Choose the winning move if available.

- Action
 Play the selected move.

- Strategy and priority

Try winning first, then block the opponent, then choose another legal move.

- Fallback
If no preferred move is available, choose a legal alternative.
# What i understand
1. Strategy
A strategy is an organized set of rules or conditions used to decide what action to take in a given situation.
2. Rule Priority
Rule priority is the order of importance assigned to rules. Higher-priority rules should be checked before lower-priority rules when conditions overlap.
3. Fallback
A fallback is the default action taken when none of the preceding conditions is met. In Python, else is commonly used to provide a fallback.

Key principle: A good decision strategy has clear rules, the correct priority order, and a valid fallback.


## CHAPTER Two (2) WEEK - 06 - READINGS [(02_STATE_AND_ACTIONS.md)]

## Learning goals
Explain what constitutes a state; distinguish possible actions from legal actions; understand why selecting and executing are separate; and describe a game's placement and movement choices using stable data.

- State is the information that describes what is happening in a system at a particular moment.
- State snapshot: A record of the state at a specific moment.
- Why state matters: It helps a program determine which actions are legal and appropriate.
- Stone Lines example: The board, current player, game phase, and match status.
Remember: State tells you what is happening now; a decision strategy uses that information to choose what to do next. 🔥
NOTE:: **The engine also supplies `game.copy()` for creating an independent snapshot. In Week 6, a strategy may work with copied state, but it must not change the real match object.**
     **A QIUCK TAKEAWAY**
- Action format: The required structure used to represent a move.
- Legal action: A move permitted by the rules in the current state.
- Game engine authority: The engine decides whether a proposed move is legal and controls how it changes the game.
The main idea: The AI suggests a move; the game engine validates and enforces the rules. 



### How to study a chapter
1. Read the goals and explain any unfamiliar words.
2. Predict the output of each example before executing it.
3. Write out a short explanation in your own words.
4. Complete the chapter's checks on paper/in your notebook.
5. Explain one idea aloud using an example outside Stone Lines.
