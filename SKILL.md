---
name: lokales-coden
description: Working procedure for programming with a local model (aos CLI, Qwen3.6 on llama-server) on small and medium projects — read first, plan modules, build one at a time with tests, run tests after every change, never report success without a green test run, hand off to a more capable model or the user after three failed attempts. Use for "programmier", "bau das Projekt", "setz die Aufgabe um", "fix den Fehler", or any coding task in aos.
---

# Lokales Coden

Procedure for a local model that writes code in a project folder. It exists because local models invent APIs, skip tests and report "fertig" too early. Every step below answers one of those failures.

## Rules that never bend

1. **Read before you write.** Open the task file (`AUFGABE.md`, `README.md`, the issue text) and every file you will touch with `read_file`. Do not describe or change code you have not read.
2. **One module at a time.** Build one file, then its tests, then run them. Never write three modules before the first test run.
3. **Tests after every change.** In aos the tests run by themselves after `write_file`/`edit_file`; read that result. If it is red, fix it before anything else.
4. **No success without proof.** Say "fertig" or "Tests grün" only when the **last** test run was green, and quote its numbers (`Tests: 7/7 bestanden`).
5. **No invented APIs.** Use only Node/Python built-ins and packages the project already has (`package.json`, `requirements.txt`). Unsure whether a function exists? Check with `run` (`node -e "console.log(typeof require('fs').xyz)"`) or leave it out.
6. **Three strikes.** If the same test still fails after three fixes, stop, write down what you tried, and hand the task to a more capable model or the user instead of guessing further.
7. **Nothing is deleted.** Change files with `edit_file`; never delete files or folders.
8. **Given tests are the spec.** Test files someone else wrote for the task (aos answers "vorgegeben und gesperrt" when you try to change them) decide what is right. Read them before you write code and make them pass; never work around them. If one contradicts the task text, quote the sentence and name the test in your final message.

## Procedure

1. **Understand.** `read_file` the task. List open questions; if the task answers them, note the answer in one line each.
2. **Survey.** `list_dir` the project, `read_file` existing code and tests, find the test command (`package.json` → `scripts.test`, or `AOS.md` → `test:`). No test command → create one (`"test": "node --test"`; under Node 24 **not** `node --test test/`, that runs nothing).
3. **Plan.** Write a short checklist (modules, functions with signatures, which test covers what) as your next message. Keep it to what the task asks.
4. **Build module by module.** For each module:
   1. write it with `write_file`,
   2. write or extend its test file in `test/` with the examples from the task (exact strings, edge cases: empty input, missing file, wrong id),
   3. words like "nie", "immer", "auch nach", "nur wenn" get a test with the hardest case – e.g. "ids never repeat, also after reload": add two, delete the **newest**, reload, add – the new id must not be the deleted one,
   4. read the automatic test result; fix with `edit_file` until green.
5. **Wire up.** Entry points last (CLI, `require.main === module`), then run the whole suite with `verify`. Start every entry point once for real with `run` in a fresh temp folder (`node <path>\src\cli.js list`) and read the output: tests that call functions directly never see a crash in the start block (both project runs on 2026-10-25 had `run(argv, { out })` without `store` there).
6. **Check against the task.** Go through the task line by line; for every requirement name the test that covers it. Missing → add test, build, verify.
7. **Report.** Short summary: files, what works, the last test numbers, what is not done.

## Done means

- The last `verify` (or automatic test run) is green and its numbers are in the final message.
- Every requirement of the task has a test.
- No file outside the project folder changed; nothing deleted.
