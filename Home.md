# Boot Loader: Where is Assembly relevant in 2017?
I researched the modern uses for assembly languages, sometimes called just [**assembly**](#background-and-definitions) or ASM, and where they are still used/required. Focusing on bootloaders, I created a bootloader that loads an [**x86**](#background-and-definitions) [**instruction set architecture**](#background-and-definitions) operating system kernel, written in C, that prints a simple line of text to the screen. Within my project, the [**kernel**](#background-and-definitions) is only relevant to demonstrating how a bootloader would be used to boot an operating system. The kernel is the central core of a computer operating system and would handle the rest of the boot process.

### Background and Definitions
#### Assembly
Assembly is not a single language, it is a group of low-level programming languages that have a strong connection to their specific architecture's machine code instructions. Assembly languages were first used to eliminate the time consuming and error prone programming that was required with early computers. They were also used to increase the speed of and reduce the size of programs.

Modern compilers are able to render higher-level languages into code that runs just as fast as hand-written assembly and with increasing processor performance, many CPUs sit idle most of the time which means that most delays come from predictable sources. This means programmers generally have to focus on bottlenecks such as paging and cache misses for increased performance before dealing with raw code execution time.

#### Kernel
The kernel is a central component of a computer's operating system. It has complete control over everything in the system and is generally one of the first programs loaded on after the bootloader. The kernel is responsible for task, process, memory, and disk management and connects the system hardware and software.

#### x86
x86 refers to a family of instruction set architectures based on the Intel 8086 CPU and its Intel 8088 variant. 

#### Instruction Set Architecture (ISA)
Instruction set architectures (ISAs) are the part of a computer that provides commands to the processor to tell it what to do.

### More Detail
My bootloader boots from scratch within QEMU, a generic machine emulator, and virtualizer. Since the bootloader is only 512 bytes, the kernel has to be located on a disk. The bootloader attempts to boot from a disk and read the kernel from that disk. It then switches to protected mode, which allows system software to access things such as paging and virtual memory, and hands over control to the kernel by calling C code from assembly.


### TEMP!


The documentation counts for 55% of your grade whether you succeed at your goal or not. Did you shoot for the moon and land among the harsh vacuum of space? You still learned something from the process, and as long as you document it well, you will get full credit.

Documentation should be posted in the form of a project website (PDF or MarkDown in a repo can also be acceptable depending on the project) and must answer the following questions:

What did you do?
Your project abstract: one catchy sentence followed by a paragraph or two. The intended audience should include people that aren't necessarily versed in Computer Architecture, but are technically competent.

Why did you do it?
A paragraph or so about why the project you chose is worthwhile and interesting.

How did you do it?
This portion can assume an audience that has taken Computer Architecture, but don't let the story you’re telling get bogged down by buzzwords. A sure sign of a bad engineer is ORA (over reliance on acronyms).

How can someone else build on it?
Include everything necessary to pick up where you left off. This should include (as appropriate):

code
schematics
scripts and build instructions
proper attribution for resources used and anything you did not write yourself
list of difficulties and ‘gotchas’ while doing this project
reflection on the project as a whole as well as your work plan
possible TODOs to extend the depth of the project
This should all be posted somewhere accessible, e.g. your project webpage or repository. Please do not literally include these question prompts and then answer them (you're better than that) - instead, use them to check that you've covered all the bases as you tell the story in the way that best makes sense for your project.