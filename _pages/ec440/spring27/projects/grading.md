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

After each lab's deadline, you take an oral check on your own code with a TA or grader. It is 40% of each of Labs 1–4 and 20% of Lab 0. <span style="color:Crimson;">**If you fail the oral check, you get 0 for the whole lab, tests included.**</span> See [Oral Checks](/ec440/spring27/projects/oral) for scheduling, the rules for each lab, and what we ask.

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
| Oral check | 40% | Both teammates together; each answers 4 of 10 questions, 25 points each. Working alone, you answer 6. See [Oral Checks](/ec440/spring27/projects/oral#labs-14). |

## Code style

Your design will also be judged by looking at your source code. We will typically look at the differences between the original Pintos source tree and your submission, based on the output of a command like <span style="color:Crimson">`diff -urpb pintos.orig pintos.submitted`</span>. We will try to match up your description of the design with the code submitted. Important discrepancies between the description and the actual code will be penalized, as will be any bugs we find by spot checks.
The most important aspects of source code design are those that specifically relate to the operating system issues at stake in the project. For example, the organization of an inode is an important part of file system design, so in the file system project a poorly designed inode would lose points. Other issues are much less important. For example, multiple Pintos design problems call for a "priority queue," that is, a dynamic collection from which the minimum (or maximum) item can quickly be extracted. Fast priority queues can be implemented many ways, but we do not expect you to build a fancy data structure even if it might improve performance. Instead, you are welcome to use a linked list (and Pintos even provides one with convenient functions for sorting and finding minimums and maximums).

Pintos is written in a consistent style. Make your additions and modifications in existing Pintos source files blend in, not stick out. In new source files, adopt the existing Pintos style by preference, but make your code self-consistent at the very least. There should not be a patchwork of different styles that makes it obvious that three different people wrote the code. Use horizontal and vertical white space to make code readable. Add a brief comment on every structure, structure member, global or static variable, typedef, enumeration, and function definition. Update existing comments as you modify code. Don't comment out or use the preprocessor to ignore blocks of code (instead, remove it entirely). Use assertions to document key invariants. Decompose code into functions for clarity. Code that is difficult to understand because it violates these or other "common sense" software engineering practices will be penalized.

In the end, remember your audience. Code is written primarily to be read by humans. It has to be acceptable to the compiler too, but the compiler doesn't care about how it looks or how well it is written.
