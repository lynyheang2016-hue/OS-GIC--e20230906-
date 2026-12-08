# OS Lab 1 Submission

Copy this template to `os-lab-YOUR_ID/lab1/README.md` in your own repository. Follow [the instructions](lab1-instruction.md). Your prediction and checkpoint answers are already saved by `oslab`; do not copy them here.

- **Student Name: Ly Nyheang**
- **Student ID: e20230906**
- **Ubuntu username on the server:gic-ly-nyheang**
- **My values** (`oslab values lab1`): file1 = , file2 = , count =

---

## Task 1: Operating System Identification

Briefly describe what you observed about your OS and kernel. Which number is the kernel version, and which is the distribution version?

Linux i4gic-os 7.0.0-44-generic #44-Ubuntu SMP PREEMPT_DYNAMIC Fri Nov  6 02:38:04 UTC 2026 x86_64 GNU/Linux
Distributor ID:	Ubuntu
Description:	Ubuntu 26.04.1 LTS
Release:	26.04
Codename:	resolute

---

## Task 2: Essential Linux File and Directory Commands

Briefly describe your experience creating, copying, renaming and deleting files. What did the last `ls` show?

/home/gic-ly-nyheang/oslab-work/lab1/task2_files
FILE1.txt
FILE2.txt
FILE1.txt
FILE1_copy.txt
FILE2.txt
FILE1.txt
FILE1_copy.txt
FILE2_renamed.txt

---

## Task 3: Package Management Using APT

Explain the difference you observed between `remove` and `purge`.

<!-- SCREENSHOT REQUIREMENT: your terminal after the purge, showing `ls -ld /etc/mc` and your prompt. -->
(images/task3.png)

---

## Task 4: Programs vs Processes

Briefly describe how you ran a background process and found it in the process list. What is the difference between a program and a process? What did you see before, during and after?  

I ran a background process using `sleep 300 &`. The `&` symbol allowed the command to run in the background while I continued using the terminal. I used `ps` to find and observe the running process in the process list.

A program is a set of instructions stored in a file, while a process is a program that is currently running.Before starting it, the process was not in the process list. During execution, I could see the `sleep` process using `ps`. After it finished, it no longer appeared in the process list.  

---

## Task 5: Multitasking

Briefly describe the multitasking you saw. How many `sleep` lines did `ps` show? What does that show about the system, and what does it **not** show about how the processor is shared?

<!-- SCREENSHOT REQUIREMENT: your terminal with the `ps` result and your prompt. -->
![Task 5](images/task5.png)

---

## Task 6: Virtualization and Hypervisor Detection  

State whether your system is running on a virtual machine or physical hardware, based on the command outputs.

<!-- SCREENSHOT REQUIREMENT: your terminal with the output of the four commands and your prompt. -->
![Task 6](images/task6.png)

---

## My Prediction: Confirmed or Corrected

For each prediction answer (`oslab predict lab1`), write **confirmed** or **corrected** and what you saw that shows it. You test the third answer (`apt-get remove`) in Task 3.  
1. **[confirmed/corrected]** — I compared my prediction about the Linux distribution and kernel with the results from `cat /etc/os-release` and `uname -r`.

2. **[confirmed/corrected]** — I compared my prediction about processes with the output of `ps` after starting background processes using `sleep 300 &`.

3. **[confirmed/corrected]** — My prediction about `apt-get remove` was confirmed because `/etc/mc` still existed after removing Midnight Commander. After running `apt-get purge mc`, the directory no longer existed.

---

## Plus / Challenge (only if you did them)

N/A

## AI Note (optional)

ChatGPT