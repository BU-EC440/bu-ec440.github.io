---
title: ""
permalink: /ec440/spring27/projects/grading
author_profile: false
classes: ec440-page
layout: single
toc: true
toc_sticky: true
toc_label: "Grading"
---

# Grading

Every lab is graded in two parts: **testing**, which checks that your code works, and an **oral check** with a TA, which checks that you understand it. In Labs 1–4, testing is 60% of the lab (public tests 40%, hidden tests 20%) and the oral check is 40%. Lab 0 has no automated tests: the TA checks your kernel monitor (40%) and DESIGNDOC (40%), and the oral check is 20%. <span style="color:Crimson;">**If you fail the oral check, you get 0 for the whole lab, tests included.**</span>

Lab grades are individual. Teammates usually get the same test score, but each student gets their own oral check score, so teammates can end up with different lab grades.

**Working alone.** If you do all of Labs 1–4 by yourself, you get a <span style="color:Crimson;">**20% bonus**</span> on your Lab 1–4 scores, with no cap: a lab score can go above 100%.

**Late submissions** follow the [late policy](/ec440/spring27/projects/#late-policies): 5 days of late tokens per team for Labs 1–4, counted in hours; Lab 0 cannot use late tokens.

## Testing

The testing grades of Labs 1–4 are fully automated, so please turn in working code or there is no credit.

* **Public tests (40% of the lab).** We check out your hand-in branch and run <span style="color:Crimson">`make grade`</span>, the same command you can run yourself.
* **Hidden tests (20% of the lab).** We then replace <span style="color:Crimson">`src/tests`</span> with the full test suite, which adds tests for the same features as the public ones, and run <span style="color:Crimson">`make grade`</span> again. Your score on the hidden tests is this part of the grade.
* Test cases have no partial credit: you pass a test case or you fail it.

<span style="color:Crimson">`make grade`</span> runs every test, adds up the points of the tests you pass in each testing set (<span style="color:Crimson">`Rubric.*`</span>), and weights the sets by the percentages in the lab's <span style="color:Crimson">`Grading`</span> file. See [Debug and Test](./test.md#2-testing) for how to run the tests and how these files work.

Lab 0 has no automated tests. The TA runs your kernel monitor and reads your DESIGNDOC instead (see [Lab 0](#lab-0)).

## Oral check

After each lab's deadline, you take an oral check on your own code with a TA or grader. It is 40% of each of Labs 1–4 and 20% of Lab 0. <span style="color:Crimson;">**If you fail the oral check, you get 0 for the whole lab, tests included.**</span> You may retake a failed oral check once; if you pass the retake, your lab score is capped at 80%. See [Oral Checks](/ec440/spring27/projects/oral) for scheduling, the rules for each lab, and what we ask.

## Lab 0

Lab 0 is an individual lab.

| Part | Weight | How it is graded |
| --- | --- | --- |
| Kernel monitor | 40% | The TA runs your kernel monitor: the `BUOS>` prompt, `whoami`, and `exit`. |
| DESIGNDOC | 40% | Your written answers to the GDB questions and the boot screenshots. |
| Oral check | 20% | One question about your own kernel monitor. See [Oral Checks](/ec440/spring27/projects/oral#lab-0). |

## Labs 1–4

| Part | Weight | How it is graded |
| --- | --- | --- |
| Public tests | 40% | The tests given to you with the lab, run with <span style="color:Crimson">`make grade`</span>. See [Testing](#testing). |
| Hidden tests | 20% | Run after the deadline. They test the same features as the public tests in different ways, so if your code really works, it passes them too. |
| Oral check | 40% | Both teammates together; 4 questions, each student answers 2, 50 points each. Working alone, you answer all 4. See [Oral Checks](/ec440/spring27/projects/oral#labs-14). |

## Code quality

Code quality has no separate weight, but it affects your grade in two ways.

**In the oral check.** You explain your own code in the [oral check](/ec440/spring27/projects/oral), so code that is hard to read, badly organized, or missing comments makes your answers harder and costs you points there.

**AI-generated code.** <span style="color:Crimson;">**If your code looks generated rather than written for Pintos, we deduct up to 20% of the lab, even if it passes the tests.**</span> Signs include code that ignores Pintos's style and its existing helpers (such as the list functions in `lib/kernel/list.h`), large amounts of repetitive code, code that nothing uses, and comments that do not match what the code does. The same applies to any code you cannot explain in the oral check.

Follow the [coding standards](/ec440/spring27/projects/reference/standards):

* Make your changes blend in with the existing Pintos code.
* Add a brief comment on every structure, structure member, global or static variable, typedef, enumeration, and function you add, and update existing comments when you change the code.
* Remove dead code instead of commenting it out.
* Use assertions to document key invariants, and split code into functions for clarity.

Design matters more than polish. The parts that relate to the OS problem, such as how you organize an inode, matter most. You do not need fancy data structures: a sorted Pintos `list` is fine for a priority queue.
