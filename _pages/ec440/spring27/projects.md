---
title: ""
permalink: /ec440/spring27/projects/
author_profile: false  
classes: ec440-page
layout: single
toc: true
toc_sticky: true
toc_label: "Pintos Project Guide"
---

# Pintos Project Guide

A significant element of this class are programming projects using [Pintos](https://pintos-os.org/). Pintos is a teaching operating system for 80x86. It is simple and small (compared to Linux). On the other hand, it is realistic enough to help you understand core OS concepts in depth. It supports kernel threads, virtual memory, user programs, and file system. But its original implementations are premature or incomplete. Through the projects, you will be strengthening all of these areas of Pintos to make it complete.

Pintos could, theoretically, run on a regular IBM-compatible PC. Unfortunately, it is impractical to supply every student a dedicated PC for use with Pintos. Therefore, we will run Pintos projects in a system simulator, that is, a program that simulates an 80x86 CPU and its peripheral devices accurately enough that unmodified operating systems and software can run under it. In this class, we will use [Bochs](http://bochs.sourceforge.net/) or [QEMU](nongnu.org/qemu/). Pintos has also been tested with [VMWare Player](https://www.vmware.com/).

These projects are challenging and have a reputation for being time-intensive, but they are also incredibly rewarding. We will try our best to help reduce the workload, but significant effort will still be required. Your feedback is invaluable—if you have suggestions to minimize unnecessary overhead, streamline assignments, or help students focus on the core concepts, please share them with us. Together, we can make this journey both productive and enjoyable.

## History

Pintos was originally developed at Stanford by Ben Pfaff blp@cs.stanford.edu to substitute for the old OS course project Nachos. After more than a decade of iterations, Pintos has been adopted by over fifty institutes as the OS course project, including Stanford, UC Berkeley, Carnegie Mellon, Johns Hopkins, and so on. You can read the original [Pintos paper](https://benpfaff.org/papers/pintos.pdf) (Yes, they even write a paper for it !) to learn the details of Pintos' design philosophy and its comparison with other instructional operating system kernels, e.g., JOS, Nachos, GeekOS, and so on.

>**Why the name "Pintos"?**
>
>First, like nachos, pinto beans are common Mexican food. Second, Pintos is small and a "pint" is a small amount. Third, like drivers of the eponymous car, students are likely to have trouble with blow-ups. —— Ben Pfaff

## Project Overview

There are five labs in total. Lab0 is designed to prepare you for the later projects and practice your GDB ability, so it is intentionally much simpler than the remaining projects. In Lab1 - 4, you will extend Pintos in different dimensions and make it more robust and powerful.

| Project  | Release | Due | Content | Weight (of final grade) |
|----------------| ----------------| ----------------|
| [Lab 0: Getting Real](./projects/lab/lab0.md) | 01/20 | 02/05 11:59 PM EST | Bootstrap Pintos | 4% |
| [Lab 1: Threads](./projects/lab/lab1.md) | 02/03 | 02/26 11:59 PM EST | Kernel Threads Scheduling | 10% |
| [Lab 2: User Programs](./projects/lab/lab2.md) | 02/26 | 03/26 11:59 PM EDT |  User programs, System calls | 13% |
| [Lab 3: Virtual Memory](./projects/lab/lab3.md)  | 03/22 | 04/21 11:59 PM EDT |  Demand Paging ([Part A](./projects/lab/lab3.md)), MMap Files ([Part B](./projects/lab/lab3b.md)) | 14% |
| [Lab 4: File Systems](./projects/lab/lab4.md) | 04/07 |  05/07 11:59 PM EDT  | File System | 14% |

<span style="color:Crimson;">**All labs are required.**</span> Together they make up 55% of your final grade. Lab 3 has two parts, demand paging (Part A) and memory-mapped files (Part B), with a single deadline.

In each lab, we will provide the public test cases to support your local development. After the deadline, we also run hidden test cases. They test the same features as the public tests in different ways, so if your code really works, it passes them too.

Labs 1–4 have no written design document. Instead, after each lab (Lab 0 included), you have an oral check with a TA on your design and code. In Labs 1–4, both teammates take the oral check together, and <span style="color:Crimson;">**each student must answer at least 40% of the questions**</span>; otherwise, that student's oral score is 0.

## Important Documentation

Before running the lab, please review the [Getting Started](#getting-started) section and the following guidance:

| Guide   |
|----------------| 
| [Setup](./projects/setup.md) | 
| [Build and Run](./projects/build.md) | 
| [Debug and Test](./projects/test.md) | 
| [Grading](./projects/grading.md) |  
| [Appendix](./projects/reference/appendix.md)|

## Groups

Lab 0 is an individual project. From Lab 1 and onwards, you work in teams of two. <span style="color:Crimson;">**A team has at most two students.**</span> We will overlap Lab 0 with the stage of forming groups. So start talking with your classmates around once the course begins! <span style="color:Crimson;">**Sign up your team by the Lab 1 release (02/03)**</span> so we can create your team repository (see [Getting Started](#getting-started)).

You may also choose to do Labs 1–4 alone. If you do all of Labs 1–4 by yourself, you get a <span style="color:Crimson;">**15% bonus**</span> on your Lab 1–4 scores, with no cap: a lab score can go above 100%. To work alone, fill in the same team sign-up form by 02/03 and choose "Alone". You then take the oral checks by yourself.



## Getting Started

Before you can compile and develop on Pintos, please read the [setup guide](./projects/setup.md) to setup the toolchain properly.

We create a private GitHub repository for you in the [BU-EC440](https://github.com/BU-EC440) organization, with the Pintos starter code already in it. You do all your work and hand-in branches there.

* **Lab 0 (individual).** <span style="color:Crimson;">**In the first week (by 01/22)**</span>, submit your GitHub username through the [GitHub username form](https://docs.google.com/forms/d/e/1FAIpQLSfbLrrHcMDZkOxgiBNzmi6X4ZZH1sU3wvWZJIkw1d4BvjD8lA/viewform). We create the repository <span style="color:Crimson">`BU-EC440/s27-lab0-<username>`</span> and send you an invitation. Accept it from your email or from [github.com/BU-EC440](https://github.com/BU-EC440).
* **Labs 1–4 (team).** Once your team is formed, one member submits the team through the [team sign-up form](https://docs.google.com/forms/d/e/1FAIpQLSfZZos3VgjfdDTZOP2ML74t-mwCiJLAu2HJIr-ClL7akMH_DQ/viewform) by the Lab 1 release (02/03). We create one team repository <span style="color:Crimson">`BU-EC440/s27-pintos-<team>`</span> and invite every member.

Then clone your repository, for example:

```
$ git clone git@github.com:BU-EC440/s27-lab0-<username>.git pintos
```

Keep your repository private: do not fork it into a public repository or copy your code anywhere public.

After your toolchain is ready, you can do a quick test. 

* If you are using docker image, run the docker image and mount your <span style="color:Crimson">`path/to/pintos`</span>

    ```
    docker run -it --rm --name pintos --mount type=bind,source=/path/to/pintos,target=/home/BUOS/pintos buec440/pintos bash
    ```
    Replace <span style="color:Crimson">`/path/to/pintos`</span> with the real path where you cloned the pintos repo, e.g., <span style="color:Crimson">`/home/yigonghu/pintos`</span>.

* If you are using a virtual machine image, start the virtual machine, open a terminal, and navigate to the pintos root directory.

When you <span style="color:Crimson">`ls`</span>, you will find there is a new directory called <span style="color:Crimson">`pintos `</span> under your home directory in the container, it is shared by the container and your host computer i.e. any changes in one will be synchronized to the other instantaneously.

Now, you can do a quick test:

```
$ cd pintos/src/threads
$ make
$ cd build
$ pintos --
```

If successful, you should see the QEMU window and If you see something like:

```
Pintos hda1
Loading............
Kernel command line:
Pintos booting with 3,968 kB RAM...
367 pages available in kernel pool.
367 pages available in user pool.
Calibrating timer...  32,716,800 loops/s.
Boot complete.
```

Your Pintos has been booted successfully, congratulations :)

You can shut down the qemu by `Ctrl+a+x` or `Ctrl+c`

Now, follow the more detailed [instructions](./projects/build.md) to browse the source tree, compile and run Pintos!

## Version Control

We will be using Git for version control in the class. If you are new to Git, there are plenty of tutorials online that you can read, e.g., [this one](https://www.atlassian.com/git/tutorials).

## Grading

Each of Labs 1–4 is graded on public tests (40%), hidden tests (20%), and a team oral check (40%). The oral check is scored out of 100. <span style="color:Crimson;">**If your oral score is below 50, you get 0 for the whole lab, tests included.**</span> You may retake a failed oral check once, within a week; a passed retake counts as 50. Lab 0 is graded on its tests (50%) and the answers in your design document (DESIGNDOC, 50%), and it also has an individual oral check on your own code, with the same rule: below 50 means 0 for Lab 0. The testing grades are fully automated, so please turn in working code or there is no credit. The [grading policy page](./projects/grading.md) lists detailed information about how grading is done.

## Submission 

All labs, Lab 0 included, are submitted through GitHub. We take a snapshot of your repository at the deadline and grade the code in the lab's hand-in branch: <span style="color:Crimson;">**lab0-handin**</span>, <span style="color:Crimson;">**lab1-handin**</span>, and so on. Commit and push your changes before the deadline. If you push to the hand-in branch after the deadline, we grade your last push and count it as late. Detailed submission instructions are on each lab's requirements page. Late submissions are handled by the late policy below.

## Late Policies

Each team has 6 days (144 hours) of late tokens in total, which you can spread across Labs 1–4. You can use them for anything, such as interviews or conferences, and we won't ask why. You do not need to fill out any form or tell us in advance: if you push to a lab's hand-in branch after the deadline, we grade your last push and deduct the late time from your team's tokens automatically. Late time is counted in hours and rounded up; for example, 2 hours 10 minutes late uses 3 hours. <span style="color:Crimson;">**Do not push to the hand-in branch after you are done, or the new push counts as late.**</span> We strongly recommend that you save your late tokens for the later labs (especially Lab 3 and Lab 4), which are much more challenging than the earlier ones.

Lab 0 is an individual lab and <span style="color:Crimson;">**cannot use late tokens**</span>: a late Lab 0 gets the penalties below directly. For Labs 1–4, once your team's late tokens run out, late submissions receive penalties as follows: 1 day late, 10% deduction; 2 days late, 30% deduction; 3 days late, 60% deduction; after 4 days, no credit.

## Cheating and Collaboration

<span style="color:Crimson;">**Warning: This class has zero tolerance for cheating. We will run tools to check your submission against a comprehensive database of solutions including past and present submissions for potential cheating. The consequences are very high.**</span>

The basic policies for the project assignments are as follows.

* Never copy project code or text found on the Internet, e.g., GitHub.
* Never share code or text on the project. That also means do not make your solutions public on the Internet.
* Never use other group's code or text in your solutions. This includes code/text from prior years or other institutions.
* You may read but not copy Linux or BSD source code. You must cite any document or code that inspired your code. As long as you cite what you used, it's not cheating. In the worst case, we deduct points if it undermines the assignment.

On the other hand, we encourage collaboration in the following form:

* Explain a concept to another student, or asking another student to explain a concept to you.
* Discuss algorithms or approaches for an exercise. But you should not exchange, look at, or copy each other's code.
* Discuss testing strategies and approaches
* Help someone else debug if they've got stuck. But you should not give that student code solutions.

The course staff will actively detect possible ethics violations. For each project submission, we will run automated cheating detection tools to check your submission against a comprehensive database of solutions including solutions on the Internet, past submissions, and solutions from other institutions.
