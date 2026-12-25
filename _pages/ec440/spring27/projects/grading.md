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

Your final grade is based on the following weights. The labs are described on the [project page](/ec440/spring27/projects/).

| Component | Weight | Graded as |
| --- | --- | --- |
| [Labs](#labs-55) | 55% | Individual (Labs 1–4 are team work) |
| Midterm | 15% | Individual |
| Final | 30% | Individual |

**Individual adjustment.** The instructor may move a student's final letter grade up or down by one step based on that student's contribution to the team labs; see the [syllabus](/ec440/spring27/#grading).

## Labs: 55%

| Lab | Weight | Done as | Graded on |
| --- | --- | --- | --- |
| Lab 0: Getting Real | 4% | Individual | [Kernel monitor 40%, DESIGNDOC 40%, oral check 20%](#lab-0) |
| Lab 1: Threads | 10% | Team of two | [Public tests 40%, hidden tests 20%, oral check 40%](#labs-14) |
| Lab 2: User Programs | 13% | Team of two | Same as Lab 1 |
| Lab 3: Virtual Memory | 14% | Team of two | Same as Lab 1 |
| Lab 4: File Systems | 14% | Team of two | Same as Lab 1 |

Lab grades are individual. Teammates usually get the same test score, but each student gets their own oral check score, so teammates can end up with different lab grades.

**Working alone.** If you do all of Labs 1–4 by yourself, you get a <span style="color:Crimson;">**15% bonus**</span> on your Lab 1–4 scores, with no cap: a lab score can go above 100%.

**Late submissions** follow the [late policy](/ec440/spring27/projects/#late-policies): 6 days of late tokens per team for Labs 1–4, counted in hours; Lab 0 cannot use late tokens.

### Labs 1–4

| Part | Weight | How it is graded |
| --- | --- | --- |
| Public tests | 40% | The tests given to you with the lab, run with <span style="color:Crimson">`make grade`</span>. |
| Hidden tests | 20% | Run after the deadline. They test the same features as the public tests in different ways, so if your code really works, it passes them too. |
| [Oral check](#oral-checks) | 40% | Both teammates together, scored out of 100. <span style="color:Crimson;">**Below 50 means 0 for the whole lab, tests included.**</span> |

Test cases have no partial credit: you pass a test case or you fail it.

### Lab 0

| Part | Weight | How it is graded |
| --- | --- | --- |
| Kernel monitor | 40% | The TA runs your kernel monitor: the `BUOS>` prompt, `whoami`, and `exit`. |
| DESIGNDOC | 40% | Your written answers to the GDB questions and the boot screenshots. |
| [Oral check](#oral-checks) | 20% | You choose one of two questions about your kernel monitor. <span style="color:Crimson;">**If you cannot answer it, you get 0 for Lab 0.**</span> |

## Oral checks

There is no written design document for Labs 1–4. Instead, after each lab, you have an oral check with a TA. We do not publish the questions in advance.

| | Lab 0 | Labs 1–4 |
| --- | --- | --- |
| Who | You alone | Both teammates together (a student working alone takes it alone) |
| Questions | Choose one of two: your kernel monitor's data structures, or how it reads and writes the console | The TA asks about your team's design and picks parts of your team's code for each of you to explain, not just the part you wrote |
| Score | Correct: full 20%. Partly correct: partial credit | Out of 100. The TA records a score and a short note for each question |
| <span style="color:Crimson;">**Fail**</span> | Cannot answer: 0 for Lab 0 | Below 50: 0 for the whole lab, tests included |
| Retake | Once, within a week; a passed retake counts as half credit (10%) | Once, within a week, with the instructor or another TA; a passed retake counts as 50 |

In Labs 1–4, <span style="color:Crimson;">**each student must answer at least 40% of the questions**</span>; otherwise, that student's oral score is 0.

### What we ask

For each significant part of a lab, the questions cover four areas.

#### Data Structures

Be ready to show the TA each new or changed <span style="color:Crimson">`struct`</span> or <span style="color:Crimson">`struct member`</span>, global or static variable, <span style="color:Crimson">`typedef`</span>, or enumeration, and to explain the purpose of each briefly. Each declaration should include the comment that should accompany it in the source code (see below).


#### Algorithms

This is where you tell us how your code works, through questions that probe your understanding of your code. We might not be able to easily figure it out from the code, because many creative solutions exist for most OS problems. Help us out a little.

Your answers should be at a level below the high level description of requirements given in the assignment. We have read the assignment too, so it is unnecessary to repeat or rephrase what is stated there. On the other hand, your answers should be at a level above the low level of the code itself. Don't give a line-by-line run-down of what your code does. Instead, use your answers to explain how your code works to implement the requirements.


#### Synchronization

An operating system kernel is a complex, multithreaded program, in which synchronizing multiple threads can be difficult. This section asks about how you chose to synchronize this particular type of activity.


#### Rationale

Whereas the other sections primarily ask "what" and "how," the rationale section concentrates on "why." This is where we ask you to justify some design decisions, by explaining why the choices you made are better than alternatives. You may be able to state these in terms of time and space complexity, which can be made as rough or informal arguments (formal language or proofs are unnecessary). 

Incomplete, evasive, or non-responsive answers lose points. See section [D. Project Documentation](https://web.eecs.umich.edu/~ryanph/jhu/cs318/fall22/project/pintos_9.html#SEC142) for sample answers to these questions for a fictitious project.

## Tests

In section [Testing](./test.md), you use <span style="color:Crimson">`make check`</span> to run our test suite on your Pintos implementation, but it only tells you each test case passes or fails. During your development, this is definitely ok, because your goal is to pass tests as many as possible.

But after your development, we need a way to assign different weights to these test cases and collect all the scores as your final testing grade. And this is exactly what <span style="color:Crimson">`make grade`</span> does. Below, let me walk you through how <span style="color:Crimson">`make grade`</span> works, taking **Lab1: threads** as an example.

In <span style="color:Crimson">`src/threads/Make.vars`</span> :

```
kernel.bin: DEFINES =
KERNEL_SUBDIRS = threads devices lib lib/kernel $(TEST_SUBDIRS)
TEST_SUBDIRS = tests/threads
GRADING_FILE = $(SRCDIR)/tests/threads/Grading
SIMULATOR = --bochs
```

<span style="color:Crimson">`TEST_SUBDIRS`</span> defines the test directories included and <span style="color:Crimson">`GRADING_FILE`</span> defines the grading file:

```
src/tests/threads/Grading :


20.0%	tests/threads/Rubric.alarm
40.0%	tests/threads/Rubric.priority
40.0%	tests/threads/Rubric.mlfqs
```

<span style="color:Crimson">`make grade`</span> will compile and run all the test cases included in TEST_SUBDIRS and collect the passed scores for testing set alarm, priority and mlfqs . Then it will calculate the final grade based on the percentage defined in the grading file.

**We require you to write down your <span style="color:Crimson">`make grade`</span> score in the README you submit** and we will contact you if your expected score has a huge difference from our testing result for you.

>**Notes for Windows**
>
>In windows, if you issue <span style="color:Crimson">`make grade`</span> to check your score locally, you may encounter the error: <span style="color:Crimson">`/bin/sh: 1: ../../tests/make-grade: not found, due to the CRLF problem`</span>.
>
>In order to solve this problem, you can download the tool dos2unix [he](https://waterlan.home.xs4all.nl/dos2unix.html#UNIX2DOS), and follow the instructions in this [blog](http://t.csdn.cn/d3Ll2) to get you out of the trouble.

## Code style

Your design will also be judged by looking at your source code. We will typically look at the differences between the original Pintos source tree and your submission, based on the output of a command like <span style="color:Crimson">`diff -urpb pintos.orig pintos.submitted`</span>. We will try to match up your description of the design with the code submitted. Important discrepancies between the description and the actual code will be penalized, as will be any bugs we find by spot checks.
The most important aspects of source code design are those that specifically relate to the operating system issues at stake in the project. For example, the organization of an inode is an important part of file system design, so in the file system project a poorly designed inode would lose points. Other issues are much less important. For example, multiple Pintos design problems call for a "priority queue," that is, a dynamic collection from which the minimum (or maximum) item can quickly be extracted. Fast priority queues can be implemented many ways, but we do not expect you to build a fancy data structure even if it might improve performance. Instead, you are welcome to use a linked list (and Pintos even provides one with convenient functions for sorting and finding minimums and maximums).

Pintos is written in a consistent style. Make your additions and modifications in existing Pintos source files blend in, not stick out. In new source files, adopt the existing Pintos style by preference, but make your code self-consistent at the very least. There should not be a patchwork of different styles that makes it obvious that three different people wrote the code. Use horizontal and vertical white space to make code readable. Add a brief comment on every structure, structure member, global or static variable, typedef, enumeration, and function definition. Update existing comments as you modify code. Don't comment out or use the preprocessor to ignore blocks of code (instead, remove it entirely). Use assertions to document key invariants. Decompose code into functions for clarity. Code that is difficult to understand because it violates these or other "common sense" software engineering practices will be penalized.

In the end, remember your audience. Code is written primarily to be read by humans. It has to be acceptable to the compiler too, but the compiler doesn't care about how it looks or how well it is written.
