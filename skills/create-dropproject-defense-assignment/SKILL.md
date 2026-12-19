---
name: create-dropproject-defense-assignment
description: Create a Drop Project defense assignment - a proctored assessment in which each student changes the code they themselves submitted to a project or exercise, to prove they wrote it. Covers deriving the defense repository from the project's, designing the requested changes, writing the defense's teacher tests, the instructions, the assignment settings, and running the two phases on the day. Use when asked to create, prepare or review a defense (defesa), a project defense, or a make-up/recurso/especial edition of one.
---

# Creating a Drop Project defense assignment

A defense is a proctored assessment where students make a small, bounded set of changes to **their
own already-submitted code**, under a clock, to show that they wrote it. It is the answer to a
project whose grade is high and whose authorship is not certain.

Everything that makes a defense different from every other assignment follows from three invariants:

1. **The starting point is the student's own project code**, not a skeleton the teacher wrote. Two
   students defending the same version start from different code.
2. **The requested changes are the only thing that may change.** Behaviour the defense did not ask
   about must still work afterwards. A student who rewrites half the project to make the new tests
   pass has not defended anything.
3. **The defense must not re-punish bugs the project already had.** The student is being assessed on
   what they do in this hour, not on what they shipped last month.

The other skills in this plugin still apply: `create-dropproject-assignment` for the mechanics of
registering and validating any assignment, and `write-dropproject-teacher-tests` for the tests. This
one is about what a defense adds on top.

## Before you start

Ask for whatever is missing - none of these is safe to invent:

- **which assignment is being defended**, and the git repository behind it. Usually a project, but a
  weekly assignment works the same way. How its test suite is built - large and partly hidden, or
  small and fully public - decides what happens to it - see [step 4](#the-original-test-suite-drop-it-or-keep-it).
- **which exam period**: normal, recurso, época especial. It goes in the name and the tags.
- **how the sittings are scheduled** - one room at once, or one turma at a time - and **the list of
  turmas with their students**, which is what fixes the number of versions. See
  [Parallel versions](#parallel-versions-are-the-norm).
- **the duration**, in minutes. It goes in the instructions.
- **the conduct rules and the code-quality penalty** for this course, which the teacher usually
  reuses verbatim from the previous edition - **except what may be consulted**. Ask explicitly
  whether the open internet is allowed or students are restricted to Moodle: it changes between
  defenses, and it is not safe to copy from last year.
- **whether this Drop Project instance supports linked defenses** (see below). If unsure, pass
  `baseAssignmentId` to `create_assignment`: an instance that supports them answers with a
  "Defense of '<id>'" section, one that does not rejects the argument.

### Two ways Drop Project can run a defense

| | Linked defense | Unlinked defense |
|---|---|---|
| How the student gets their code | Drop Project serves the project submission back to them, and every submission is compared against it | the instructions tell them to start a project and paste in their own code |
| Guard against rewriting | `maxChangedLines`, enforced on submission | none, teacher inspects afterwards |
| Phases | checkpoint phase, then the defense itself | one phase |
| Requires | a Drop Project with the defense feature | any Drop Project |

Prefer the linked defense when the instance offers it. Everything below describes it, with the
unlinked differences called out. `baseAssignmentId` and `maxChangedLines` are ordinary arguments of
`create_assignment` and `edit_assignment`, so a defense can be registered end to end over MCP.
**Releasing the instructions is the one thing that is not** - it is a toggle on the assignments list
in the web ui, and it is what starts the defense.

### Parallel versions are the norm

A single version is a single answer to copy. Real defenses ship several versions that are
**structurally parallel and factually different**: the same number of changes, the same kinds of
change, the same number of tests, different specifics. Each version is a separate assignment and a
separate repository (`defesa-v1`, `defesa-v2`, ...), `PRIVATE`, with its own slice of the students in
`assignees`.

How many versions depends on how the sittings are scheduled, and the two cases are different:

- **A project defense** is one sitting, everyone at once, in the same room. Two or three versions are
  enough: they split the room so that neighbours are not solving the same exercise.
- **A weekly assignment or mini-ficha defense** is sat **in the practical class, one turma at a
  time**, hours or days apart. So there must be **as many versions as there are turmas**: the moment
  the first turma leaves the room, its instructions are in the hands of every colleague who has not
  sat it yet, and a shared version stops measuring anything. One version per turma, `assignees` set
  to that turma's students, and the instructions of each released only when that turma sits.

Version parity is a grading fairness requirement, not a nicety, and it gets harder the more versions
there are - with one per turma, write the first version fully and then derive the rest from it
change by change. `references/change-catalog.md` explains how to keep versions equivalent.

## 1. Derive the defense repository from the project's

The defense repository is a copy of the project's teacher repository, with the reference solution
carried forward. Do not start from an empty project.

```bash
gh repo create <ORG>/defesa-v1 --private
git clone git@github.com:<ORG>/<project repo>.git defesa-v1
cd defesa-v1
git remote set-url origin git@github.com:<ORG>/defesa-v1.git
```

Then strip what a defense does not need, which is most of the delivery machinery:

- **the original test classes - only when the suite is dropped.** Delete `TestTeacherP1`,
  `TestTeacherHidden*` and friends. **Keep** the classes that only hold shared fixtures and builders
  (`TestTeacherCommon*`) - the defense tests extend them, and adapting a fixture is often how a
  defense test gets the input it needs. When the suite is small and fully public, as in a weekly
  assignment, keep the original tests as they are. See
  [step 4](#the-original-test-suite-drop-it-or-keep-it).
- **the shade plugin, jacoco**, and any other build plugin that only existed to let students
  package or cover the project. A defense accepts no student tests.
- rename the `artifactId` after the defense.

**Keep every `<dependency>` of the project's pom, with the same version**, even the ones the
defense does not need, such as a GUI simulator in `runtime` scope. Drop Project rejects a
submission whose pom has dependencies the assignment's pom doesn't have ("Extra dependencies
found"), and the students upload the code they submitted to the project, pom included. If a
dependency is stripped from the defense, every student is blocked at the project structure check
until they edit the pom themselves.

The package must stay **exactly** the same as the project's: the students' own classes declare it,
and Drop Project derives the field from the linked assignment.

## 2. Design the changes

Four to six changes, sized so that a student who genuinely wrote the project finishes comfortably
inside the duration. The ones that work in practice, and how to keep versions parallel, are in
[references/change-catalog.md](references/change-catalog.md).

The constraints specific to defenses, on top of ordinary exercise design:

- **Every change is completely independent of the others.** A student who skips change 2, or gets
  it wrong, must lose change 2's tests and as close to nothing else as possible. Under a clock this
  is what makes the grade a measurement: each change is scored on its own, in any order the student
  chooses to attempt them. So no change builds on another ("the tool from change 2 now also..."), no
  change alters something another change needs, and no two changes touch the same function or the
  same rule - even when they look separate, a student who botches one in that shared edit botches
  both. When two candidate changes cannot be made independent, replace one with another change of
  the same archetype; do not order them and hope. The tests must then preserve that independence,
  which is [step 4](#4-write-the-defense-tests).
- **Build on the project's mandatory functionality.** If the project marked a subset of its tests
  mandatory, the defense belongs on top of exactly that. Where it did not, at least avoid anything
  that was only ever covered by the project's *hidden* tests - the student never saw those fail and
  never got the chance to fix them, so building on that ground grades an old bug.
- **Do not use, as an oracle, a function the defense itself changes.** If change 4 rewrites
  `toString()`, no other defense test may assert through `toString()`. This is the single most
  common way a defense cascades one mistake into five failures.
- **Avoid the domain's known pitfalls.** Every project has behaviour that most students got subtly
  wrong and the tests never caught. Building a defense change on top of that measures the project
  again.
- **When the original tests are kept, no change may contradict them.** A change should *extend* the
  program - a new case, a new kind of object, a new function - so that every original test still
  passes once it is made. A change that alters what an existing test asserts (a new cost for a move
  the tests already make, a format the tests already check, a move the tests expect that is now
  forbidden) forces the kept tests to be adapted, and then the original tests stop meaning "what
  already worked": a student who submits their untouched project fails some of them, and the
  instructions can no longer say that they must keep passing. Check every change against the kept
  suite while designing it, not after writing the tests. **If a change would require adapting any
  original test, stop and warn the teacher**: name the tests it contradicts and why, and propose an
  alternative change of the same archetype and size that leaves them intact - usually by applying
  the new rule only to a new case the original tests never exercise (a new kind of animal, terrain or
  object, a new configuration flag). Adapt original tests only if the teacher, warned, decides to
  keep the change.

## 3. Apply the changes to the reference solution

`src/main` of the defense repository must be **the project's reference solution with the requested
changes implemented**. This is not documentation, it is load-bearing:

- assignment validation builds this project and runs the defense tests against it, so the tests
  cannot be validated at all without it.
- Drop Project compares `src/main` of the two teacher repositories to tell you how many lines your
  own solution changes, which is how [step 8](#8-choose-maxchangedlines) picks the budget.

Implement the changes the way a student is expected to: if the instructions say a new subclass, add
a subclass, not a special case in the parent. Your diff is the reference for what "a bounded change"
means here.

**Commit each change on its own**, one commit per numbered instruction. That is what lets
[step 6](#6-verify-locally-then-push) revert them one at a time to check that the tests of the
others do not depend on them.

## 4. Write the defense tests

Follow `write-dropproject-teacher-tests` for how the assertions themselves are written. A defense is
a **time-bound** assessment, so the rules from that skill that turn on the clock all apply:

- **All tests public.** No `TestTeacherHidden*` classes: a student who cannot see how they are doing
  in a proctored hour just panics.
- **No progressive disclosure.** Never gate a test behind another one. A student who runs out of
  time on change 2 must still be able to score changes 3 to 6.
- **Feedback like a mini-test**: enough to act on, and the last assertion of each test function gives
  no hint about inputs or expected values.

On top of that, six things are specific to defenses:

**One test class, named after the defense.** `TestTeacherDefesa` (or
`TestTeacherDefesa<Version>` when several versions share an organization). Defending a project, it
extends the fixture class kept from it; defending a weekly assignment, it simply sits next to the
original test class.

**Ordered by the instructions, not by difficulty.** Students work through the changes in the order
they are written down, so `test_001_` covers instruction 1. This is the one place where the ordering
rule in `write-dropproject-teacher-tests` bends: under a clock, a report that matches the
instructions is worth more than a report that ramps up in difficulty.

**Adapt the project's fixtures rather than inventing new inputs.** The students have seen the
project's test data pass; reusing the same board, the same input file, the same sequence of actions
keeps the defense about the change. Editing the fixture is normal - `defesa-v1` changed the
languages in the shared player fixture so the same helper could feed a test about a tool that only
works for C programmers.

**Reach everything the defense adds by reflection, never by naming it in the test source.** This is
the one that bites hardest, because it does not fail like a test - it fails like a build. The teacher
tests are compiled together with the student's own code, so a test that writes `pessoa.cidade` or
`new Pessoa(n, a, c)` stops compiling the moment the student has not written that attribute or
constructor *yet*, or has named it something else. The whole submission then scores zero, including
the changes they had already finished. Under a clock that is the difference between a bad grade and
no grade at all.

So look up what the defense asks the student to add - a field, a constructor, a method - with
`getDeclaredField`, `getDeclaredConstructor` or the `findStaticMethodStartingWith` helper from
`write-dropproject-teacher-tests`, call `setAccessible(true)`, and `fail(...)` with the missing
signature spelled out in full:

```java
private Field campoCidade() {
    try {
        Field campo = Pessoa.class.getDeclaredField("cidade");
        campo.setAccessible(true);
        return campo;
    } catch (NoSuchFieldException e) {
        fail("A classe Pessoa não tem nenhum atributo chamado 'cidade'");
    }
    return null;
}
```

A student who called it `localidade` now fails one test with a sentence that tells them what to
rename, instead of failing all of them with a compiler error. Code the defense does *not* change is
the opposite case: name it directly, so it compiles against what the student already had.

**Isolate each change's tests from every other change.** The changes were designed independent
([step 2](#2-design-the-changes)); the tests are where that independence is kept or lost. The goal:
a change that is missing, or wrong, fails its own tests and leaves the others' results as they would
otherwise be. Concretely:

- **one test function covers one change.** Never assert two changes in the same function, and never
  share a helper whose result depends on a change.
- **no test asserts through what another change modifies** - a format, a rule, an end condition.
  If change 4 rewrites `toString()`, the tests of changes 1, 2, 3 and 5 never read `toString()`.
- **keep every other test's fixture out of each change's reach**, so a wrong implementation that
  leaks beyond its case does not leak into other results. If change 4 forbids `Green` programmers
  from squares that are multiples of 5, no other test moves a `Green` programmer or lands anyone on
  a multiple of 5 - a student who applied the restriction to everyone loses change 4, not changes 1
  to 5. If change 2 adds a new abyss, no other test's board contains one. If change 5 changes how
  the game ends, no other test plays a game to its end.
- **each test builds its own scenario** through the original API, from the shared fixtures, and
  never relies on state a test of another change left behind.

Zero impact is not always possible - a student who breaks the constructor while making change 3
fails everything, and that is invariant 2 doing its job. What must never happen is a change that is
merely missing, or wrong in its own rule, costing the tests of another one. [Step 6](#6-verify-locally-then-push)
checks this mechanically.

**Test that the untouched behaviour survived.** This is invariant 2, and it is the part teachers
forget. Two ways, both cheap:

- Any test for a change to an *existing* function must also assert the cases the change does not
  affect. A test for a new `toString()` format checks the new type *and* that the other types still
  print what they always printed.
- Every defense test should reach its assertion by driving the original API - build the board, hire
  the employee, move the player - so a student who broke the constructor to make change 3 pass fails
  visibly.

### The original test suite: drop it or keep it

Whether the original tests ship alongside the defense tests depends on how that suite is built, not
on what the assignment is called. The two answers are opposite. A project usually has the first kind
of suite and a weekly assignment the second, but not always: a project delivered in small parts, each
with a small public suite, works as a weekly assignment. Ask the teacher when unsure.

**A large or partly hidden suite: drop it.** Its results would bury the eight that matter, and the
hidden part holds tests the student never saw fail - keeping it re-punishes bugs the project already
had, which is invariant 3. The two techniques above are the guard against rewriting, and they are
enough.

**A small, fully public suite: keep it, unchanged.** It is small enough not to drown the defense
results, all of it is public, and the student already saw it pass when they submitted - so keeping
it re-punishes nothing and enforces invariant 2 with tests the student already recognises. That only
holds while the kept tests are the ones the student saw pass, which is why the changes are designed
not to contradict them ([step 2](#2-design-the-changes)). Concretely:

- keep the original test classes as they are, and add `TestTeacherDefesa` next to them.
- **strip the gates that make one original test depend on another.** Weekly suites often carry a
  `if (passed < 9) { fail(...) }` at the top of the last few tests, which is fine over a week and
  wrong under a clock: one mistake then costs three results and the report stops measuring what the
  student did in this hour. This is the same rule as **no progressive disclosure** above, applied to
  the tests that are being kept - the names and the numbering stay, only the gate goes.
- **no original test may contradict the defense.** Step 2 should already have ruled this out; go
  through the changes one by one against the original suite again anyway, because this is the step
  that gets missed. If a change still contradicts an original test, warn the teacher and propose a
  different change, as in step 2. Only if the teacher keeps the change, delete or adapt each test it
  contradicts - otherwise the student is graded down for doing exactly what was asked - and mark
  every adapted assertion with a comment saying it follows the defense's rules.
- keep the original names and the original `test_00N_` numbering, so a student reading the report
  recognises which results are old and which are new. Number the defense tests in their own class,
  from 1, following the instructions.
- **make the original class report first.** With two test classes the report order stops being
  automatic, and the original results belong on top: the first thing a student has to know is
  whether they broke what already worked. In JUnit 5 that is `@Order(1)` on the original class and
  `@Order(2)` on the defense's - plus the surefire configuration in the mechanics table of
  `write-dropproject-teacher-tests`, **without which those two annotations do nothing at all**.
- run the original suite against both reference solutions before pushing: the defense's
  ([step 3](#3-apply-the-changes-to-the-reference-solution)) and the original assignment's, which is
  the code every student starts from. All of it must pass against both. A failure against the
  defense's is a test the defense contradicts and you missed; a failure against the original's is an
  original test that was changed, and both go back to the teacher with an alternative change.

Announce the count of **defense** tests in the instructions ("estas alterações traduzem-se em 8
testes"), and keep it true when tests are added or removed. When the original tests are kept, say so
too, and say that they must still pass - it is the same grading criterion as invariant 2, and the
student will see those results in the report either way. That sentence is only true if no original
test was adapted. If the teacher chose to keep a change that required adapting some, the
instructions must say which original tests were adapted to the new rules and only pass once the
change is made, and that the rest must keep passing - a student who sees an original test fail
before touching the code must not think their project is broken.

## 5. Write the instructions

Use [references/instructions-template.md](references/instructions-template.md), which is the
structure last year's defenses used: conduct rules, duration, introduction with the number of
changes and tests, then the numbered changes.

Two rules that matter more than the rest:

- **Never mention the line budget.** Not the number, not that a budget exists. Drop Project
  deliberately does not show `maxChangedLines` to students, because a budget that is visible becomes
  a target to work up to instead of a limit that catches rewrites. Only the rejection message is
  shown, and only if they hit it.
- **State that the original behaviour must survive**, in the introduction, in the teacher's own
  words. It is a grading criterion, so it belongs in the instructions.

**When the assignment being defended was done in groups**, the first numbered instruction is
`AUTHORS.txt`: a project made in pairs is defended individually, so the student has to cut the file
down to their own number and name. A weekly assignment or mini-ficha is already individual, so its
`AUTHORS.txt` names one student and there is nothing to cut - drop the instruction entirely rather
than asking for a change that is a no-op, and start the numbering at the first real change.

## 6. Verify locally, then push

```bash
mvn -q test -Ddp.argLine=
```

The tests must pass against the reference solution built in step 3.

Then check that the changes are independent in the tests too, one change at a time, using the
per-change commits from step 3:

```bash
git revert --no-commit <commit of change N>
mvn -q test -Ddp.argLine=        # only change N's tests may fail
git revert --abort
```

Do the same with a plausible *wrong* version of each change wherever one comes to mind - the
restriction applied to every programmer, the inclusive boundary made exclusive, the new type
registered with the wrong id. In every run, any failure outside change N's tests is a dependency:
fix the fixture or the assertion of the test that failed, or, if the changes themselves interact,
go back to [step 2](#2-design-the-changes) and replace one of them.

Then commit and push, and note the **SSH** url.

## 7. Register the assignment

Register it with `create_assignment` the way `create-dropproject-assignment` describes, then install
the deploy key and connect it. The settings a defense wants:

| Argument | Value | Why |
|---|---|---|
| `assignmentId` | e.g. `lp2-2526-defesa-v1` | course, year, `defesa`, version |
| `packageName` | **the project's**, unchanged | the students' own classes declare it |
| `visibility` | `PRIVATE` | one version per slice of the class |
| `assignees` | the student ids sitting this version | with `PRIVATE`, this is the whitelist |
| `minGroupSize`, `maxGroupSize` | `1` and `1` | a defense is individual even when the project was not |
| `tags` | e.g. `25/26,lp2,defesa` | |
| `baseAssignmentId` | the id of the assignment being defended | what makes it a linked defense |
| `maxChangedLines` | see [step 8](#8-choose-maxchangedlines) | only valid together with `baseAssignmentId` |
| `dueDate` | leave unset | the clock is the session, not a date |
| `acceptsStudentTests` | unset | |
| `hiddenTestsVisibility` | unset | a defense has no hidden tests |
| `cooloffPeriod` | leave unset | a student debugging under a clock resubmits often |

Passing `baseAssignmentId` overwrites `packageName`, `minGroupSize` and `maxGroupSize` with the
defended assignment's package and a group size of 1 - none of those is the defense's to choose, and
the tool's answer says so. The caller must own the defended assignment, or be authorized on it.

Nothing else is needed in the web ui at registration time. The one toggle that lives only there is
**release defense instructions**, which is [step 9](#9-run-the-two-phases-on-the-day).

For an unlinked defense, leave `baseAssignmentId` and `maxChangedLines` unset and add, as
instruction 1 of the exercise, that the student must create a project and paste in their own code
from the assignment being defended.

## 8. Choose maxChangedLines

The assignment form tells you how many lines your reference solution changes under `src/main`
relative to the project's, and so does every submission's page. To get the number before any of that
exists, diff the two teacher repositories yourself - blank lines do not count, so leave them out:

```bash
diff -ru --ignore-blank-lines <project repo>/src/main <defense repo>/src/main \
  | grep -E '^[+-]' | grep -vE '^(\+\+\+|---)' | grep -vcE '^[+-][[:space:]]*$'
```

That number is the floor, not the budget: students write more verbosely than the reference solution,
and they refactor a little while they work.

Roughly two to three times the reference divergence is a sane starting point. What the budget has to
do is catch a *rewrite*, not a wide solution. Leaving it unset is a legitimate choice: the divergence
is still measured and shown to you on every submission, it is simply never rejected.

What counts, exactly:

- everything under `src/`, so `AUTHORS.txt` and `README.md` are free
- blank lines never count, and neither do line-ending or trailing-whitespace differences, so a
  student on Windows is not penalised for unzipping
- a renamed file counts as a full deletion plus a full addition, which is worth remembering before
  asking students to rename a class
- a changed binary file counts as one line

## 9. Run the two phases on the day

The linked defense has a checkpoint phase before the defense proper. It exists so that a student is
not discovering that their project does not build on the exam room's machine at minute one.

| When | State | What happens |
|---|---|---|
| Before the session | assignment **active**, instructions **not released** | students download their project submission, get it running, and submit it back unchanged. Divergence from the original is recorded but never rejected, and no build report is shown. Teachers already see phase 2, so they can rehearse |
| Start of the session | teacher toggles **release defense instructions** | the instructions appear and `maxChangedLines` starts being enforced |
| End of the session | teacher toggles it back off | the instructions are hidden again and the assignment is deactivated, which ends the defense |

Two things to warn the teacher about:

- **The instructions are invisible to students until released, and this is the whole point.** Being
  able to see them earlier is being able to prepare. Activate the assignment early; release the
  instructions late. With one version per turma, this cycle runs once per turma: release that
  version's instructions when the class starts, toggle them back off when it ends, and leave every
  other version unreleased in the meantime.
- **A student who never submitted to the project cannot submit to the defense at all.** Drop Project
  needs a base submission to compare against and rejects the upload without one. Find those students
  before the day.

Which submission is the base: the group's submission marked as final for the project assignment, or
the most recent validated one if none was marked. All the groups the student belongs to are
searched, so a project done in pairs and defended alone resolves correctly.

## 10. Before the session, check

- [ ] `mvn -q test -Ddp.argLine=` passes against the defense's reference solution.
- [ ] The validation report has no errors, for **every** version.
- [ ] The number of tests announced in the instructions matches the number of test methods.
- [ ] No test asserts through a function that the defense itself asks the student to change.
- [ ] Reverting any one change from the reference solution, or replacing it with a plausible wrong
      version, fails only that change's tests.
- [ ] No test names, in its source, an attribute, constructor or method that the defense asks the
      student to add - those go through reflection, or a student who has not written it yet fails to
      compile and scores zero on everything.
- [ ] The tests still compile and run against the *original* assignment's reference solution, not
      only against the defense's. That is the code every student starts the session with.
- [ ] No test covers behaviour that the project only checked in a hidden test.
- [ ] When the original tests are kept: they are all there, unchanged, and they all pass against
      both the original assignment's reference solution and the defense's. Any exception was
      reported to the teacher, kept by their decision, and is named in the instructions.
- [ ] Every version asks for the same number and kind of changes, and yields the same number of
      tests.
- [ ] Defending a weekly assignment or mini-ficha: there is one version per turma, and no version is
      shared by two turmas that sit at different times.
- [ ] The instructions never mention the line budget.
- [ ] `assignees` covers every student sitting, across the versions, with nobody listed twice and
      nobody missing.
- [ ] Every listed student has a submission to the project assignment.
- [ ] The assignment is active and the instructions are **not** released.
- [ ] You opened the assignment as a teacher and read the instructions as the students will see them.

## Notes

- The defense's repository diverges from the project's the moment you push. When the project is fixed
  mid-semester, the fix does not reach the defense: re-apply it and `refresh_assignment`.
- Defenses are per-edition. Reusing last year's means the `reuse-dropproject-assignment` flow plus
  new changes, since last year's students kept their instructions.
- Archive the versions once the defense is graded, so they stop appearing in the assignment list.
  Archiving keeps the submissions and the grades.
