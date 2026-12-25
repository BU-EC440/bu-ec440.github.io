---
title: ""
permalink: /ec440/spring27/projects/oral
author_profile: false
classes: ec440-page
layout: single
toc: true
toc_sticky: true
toc_label: "Oral Checks"
---

# Oral Checks

After each lab's deadline, you meet a TA or grader for an oral check on your own code. The oral check is 40% of each of Labs 1–4 and 20% of Lab 0 (see [Grading](/ec440/spring27/projects/grading)). <span style="color:Crimson;">**If you fail the oral check, you get 0 for the whole lab, tests included.**</span>

## Scheduling

Oral checks take place on three days in the week after each deadline. On each day, the TA and the graders hold sessions at different times. Sessions are walk-in. Come to any session with your whole team. Each oral check has a time limit: 30 minutes per team, or 15 minutes for Lab 0. <span style="color:Crimson;">**Questions you have not answered when time runs out get 0.**</span> If you use late tokens, you still take the oral check on one of these days, after you submit. Do not share the oral questions with other students.

## How it works

1. Come with your whole team and a laptop with your hand-in code checked out. For Lab 0, each of you brings your own.
2. The examiner shows you the questions: two for Lab 0, ten for Labs 1–4. We do not publish them in advance.
3. You decide who answers which questions (see the rules for [Lab 0](#lab-0) and [Labs 1–4](#labs-14)).
4. For each question, the student answering it opens the code, shows the data structures you added or changed, explains how the code works, and says why you designed it that way. Your partner may not help.

   You may look at your own code and your own notes. <span style="color:Crimson;">**You may not use AI tools or the internet.**</span>
5. The examiner asks follow-up questions about your code, for example why a line is there or what would happen if it changed.
6. The examiner records a score and a short note for each question.

Explain at a level between the assignment and the code: do not repeat the assignment, and do not read your code line by line. Incomplete or evasive answers lose points.

## Lab 0

* You and your Lab 1–4 teammate meet a TA or grader together. The examiner asks two questions about your kernel monitors: their data structures, and how they read and write the console. Each of you answers one, about your own code, and you decide who answers which. If you work alone, you come alone and choose one of the two.
* A correct answer earns the full 20%, and a partly correct answer earns partial credit.
* <span style="color:Crimson;">**If you cannot answer it, you get 0 for Lab 0.**</span>
* If you get 0 this way, you may retake the oral check once, within a week, with the TA. If you pass the retake, you get back your kernel monitor and DESIGNDOC scores, but your oral score stays 0.

## Labs 1–4

There is no written design document for Labs 1–4; the oral check replaces it. Both teammates take it together; a student working alone takes it alone.

* The examiner brings 10 questions about your team's design and code, worth 25 points each.
* <span style="color:Crimson;">**Each student chooses 4 different questions to answer**</span>, so a team of two answers 8 of the 10. You decide together who answers which. <span style="color:Crimson;">**A student working alone chooses 6.**</span>
* Each student's oral score is out of 100. In a team, it is the points from your own 4 answers. Working alone, it is the points from your 6 answers (out of 150), scaled to 100.
* <span style="color:Crimson;">**If your oral score is below 50, you get 0 for the whole lab, tests included.**</span>
* If you score below 50, you may retake the oral check once, within a week, with the TA. A passed retake counts as 50.

## What we ask

Lab 0 has two questions. In Labs 1–4, the 10 questions cover the main parts of each lab.

### Lab 0: Getting Real

* **Kernel monitor:** the data structures your kernel monitor uses, and how it reads input from and writes output to the console.

### Lab 1: Threads

* **Alarm clock:** what happens when a thread calls `timer_sleep()`, what the timer interrupt handler does, and how you avoid races between them.
* **Priority scheduling:** how the highest-priority waiter wakes first on locks, semaphores, and condition variables; how priority donation works in `lock_acquire()` and `lock_release()`, including nested donation and multiple locks; and races in `thread_set_priority()`.
* **Advanced scheduler:** where and how often you update `recent_cpu`, `load_avg`, and priorities, and how your fixed-point arithmetic works.

### Lab 2: User Programs

* **Argument passing:** how you parse the command line and set up the user stack.
* **System calls:** how file descriptors map to open files; how the kernel reads and writes user memory safely; how `wait`, `exit`, and `exec` work and synchronize between parent and child; and how you handle bad pointers and free resources when a process is killed.

### Lab 3: Virtual Memory

* **Page table management:** how you find a page's entry in your supplemental page table, and how you handle accessed and dirty bits.
* **Paging to and from disk:** how you choose a frame to evict, how you update page tables when a frame changes owner, how you keep a process from touching a page while it is being evicted, how you handle faults on paged-out memory inside system calls, and how your VM synchronization avoids deadlock.
* **Stack growth:** how you decide that a page fault should grow the stack.
* **Memory-mapped files:** how mappings fit into your VM design, and how faulting in and evicting mapped pages differ from swap pages.

### Lab 4: File Systems

* **Indexed and extensible files:** your inode layout and the largest file it supports, and how you handle two processes extending a file, or one reading while another writes, at the same time.
* **Subdirectories:** how you resolve absolute and relative paths, how you prevent races on directory entries, and what happens when someone removes an open directory or a process's current directory.
* **Buffer cache:** your replacement policy, write-behind, read-ahead, and how you keep a block from being evicted while a process is using it.
