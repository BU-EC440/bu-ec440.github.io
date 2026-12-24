---
title: ""
permalink: /ec440/spring27/projects/lab3
author_profile: false  
classes: ec440-page
layout: single
---

# Lab 3: Virtual Memory

<span style="color:red">Due: Wednesday 04/21 11:59 PM EDT (night)</span>

Lab 3 has two parts with a single deadline: **Part A, demand paging** and **Part B, memory-mapped files**. Submit both parts together in the <span style="color:Crimson;">**lab3-handin**</span> branch. The links to both parts are [at the end of this page](#sections).

## Part A: Demand Paging


**By now you should have some familiarity with the inner workings of Pintos.**

* Your OS can properly handle multiple threads of execution with proper synchronization, and can load multiple user programs at once.
* However, the number and size of programs that can run is limited by the machine's main memory size. In this assignment, you will remove that limitation.

<span style="color:Crimson;">**You will build this assignment on top of the last one.**</span>

**Test programs from project 2 should also work with project 3.** You should take care to fix any bugs in your project 2 submission before you start work on project 3, because those bugs will most likely cause the same problems in project 3.

**You will continue to handle Pintos disks and file systems** **the same way you did in the previous assignment** (see section [Using the File System](./lab2_background.md#2-using-the-file-system)).

## Sections

**Part A: Demand Paging**

* [Background](./lab3_background.md)

* [Part A Requirements](./lab3_requirement.md)

* [Part A FAQ](./lab3_faq.md)

**Part B: Memory-Mapped Files**

* [Part B Requirements](./lab3b_requirement.md)

* [Part B FAQ](./lab3b_faq.md)

# Acknowledgment
Part of this project's description and exercise is borrowed from the JHU CS318.
