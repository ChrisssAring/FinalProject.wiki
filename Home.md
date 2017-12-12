# Boot Loader: Where is Assembly relevant in 2017?
I researched the modern uses for assembly languages, sometimes called just [**assembly**](#background-and-definitions) or ASM, and where they are still used/required. Focusing on bootloaders, I created a bootloader that loads an [**x86**](#background-and-definitions) [**instruction set architecture**](#background-and-definitions) operating system kernel, written in C, that prints a simple line of text to the screen. Within my project, the [**kernel**](#background-and-definitions) is only relevant to demonstrating how a bootloader would be used to boot an operating system. The kernel is the central core of a computer operating system and would handle the rest of the boot process.

I have always been interested in how assembly languages work and interact with processors. After researching the different areas where assembly languages are still used and/or required to complete tasks, I felt like a bootloader would be both interesting and valuable. Since bootloaders don't have access to operating system routines, frequently use low-level features, and need to be compact, they are normally built entirely in assembly. The bootloader that I made uses BIOS interrupts to access memory outside of the 512 byte boot sector and to print important text to the screen such as disk errors, and the different modes it enters. There were many different areas that needed to be addressed when creating the bootloader which gave me lots of practice with x86 assembly, general computer architecture, and logic.

Assembly languages are still used and/or required in many areas. Assembly languages are needed in most of these areas because the tasks require precise timing, need to be done within specific time constraints, need to be ultra-optimized, or need to access instructions and operations that are not implemented in a compiler. Some of these areas are:
* Device drivers
* Interrupt handlers
* Programs that make use of instructions not implemented in a compiler such as a bitwise rotation
* Code that requires ultra-optimization
* Medical equipment
* Autopilot and various aircraft programs
* Bootloaders
* Computer Viruses
* MORE

### Background and Definitions
#### Assembly
Assembly is not a single language, it is a group of low-level programming languages that have a strong connection to their specific architecture's machine code instructions. Assembly languages were first used to eliminate the time consuming and error prone programming that was required with early computers. They were also used to increase the speed of and reduce the size of programs.

Modern compilers are able to render higher-level languages into code that runs just as fast as hand-written assembly and with increasing processor performance, many CPUs sit idle most of the time which means that most delays come from predictable sources. This means programmers generally have to focus on bottlenecks such as paging and cache misses for increased performance before dealing with raw code execution time.

#### Kernel
The kernel is a central component of a computer's operating system. It has complete control over everything in the system and is generally one of the first programs loaded on after the bootloader. The kernel is responsible for task, process, memory, and disk management and connects the system hardware and software.

#### x86
x86 refers to a family of instruction set architectures based on the Intel 8086 CPU and its Intel 8088 variant.

#### MIPS
MIPS is a reduced instruction set computer instruction set architecture which means it only has some of the instructions. It can not work with every instruction.

#### Instruction Set Architecture (ISA)
Instruction set architectures (ISAs) are the part of a computer that provides commands to the processor to tell it what to do.

### Guide / More Detail
#### Background
When a computer boots the BIOS has control but does not know how to load an operating system or where it is located. After it runs all of its checks and various operations, it hands over control to the boot sector which is located in the first sector of the disk. The boot sector is 512 bytes and ends with 0xAA55. The BIOS will check that bytes 511 and 512 are set to be 0xAA55 to make sure that the boot sector is actually bootable and working. It will then hand over control to the boot loader located in the 512-byte boot sector which can either hand over control to another bootloader or boot into the operating system. The bootloader that I made prints text to inform the user of any disk errors and what mode it is in, protected VS real.

My bootloader boots from scratch within QEMU, a generic machine emulator, and virtualizer. Since the bootloader is only 512 bytes, the kernel has to be located on a disk. The bootloader attempts to boot from a disk and read the kernel from that disk. It then switches to protected mode, which allows system software to access things such as paging and virtual memory, and hands over control to the kernel by calling C code from Assembly.

#### Guide / Steps
First, the environment has to be set up. I ran QEMU on OSX to emulate an x86 system. The next step is to create a simple bootloader in x86 assembly. I created a simple Assembly file that would write a blank 512-byte boot sector that with the last two bytes set to be 0xAA55.

```
loop:
    jmp loop

times 510-($-$$) db 0
dw 0xaa55
```

I then tested my environment and the simple boot sector by compiling the code with NASM and running it with QEMU.
```
nasm -f bin bootTest.asm -o bootTest.bin
qemu-system-i386 -fda bootTest.bin
```

To print text to the screen we can set register _ah_ to 0x0e which tells it we want to run the Display Character function. We then set register _al_ to the letter we want to type and call BIOS interrupt 0x10 for video services. We can keep updating the register and recalling the interrupt for as many characters that we want to type. I moved this to it's own file and created a simple loop to loop through strings. This way I could reuse the function to type multiple different characters and strings in the window. The main part of the print loop looks like this:
```
start:
    mov al, [bx]	; Base address of the string
    cmp al, 0		; If '0' we are at end of string
    je done		; Break loop
    mov ah, 0x0e	; BIOS interrupt
    int 0x10		; Interrupt vector (Video Services)
    add bx, 1		; Add 1
    jmp start		; Loop
```

The next step is to make sure that our bootloader can access memory outside of the boot sector's 512 bytes.


Our OS won't fit inside the bootsector 512 bytes, so we need to read data from a disk in order to run the kernel.

Thankfully, we don't have to deal with turning spinning platters on and off, we can just call some BIOS routines, like we did to print characters on the screen. To do so, we set al to 0x02 (and other registers with the required cylinder, head and sector) and raise int 0x13

You can access a detailed int 13h guide here

On this lesson we will use for the first time the carry bit, which is an extra bit present on each register which stores when an operation has overflowed its current capacity:

mov ax, 0xFFFF
add ax, 1 ; ax = 0x0000 and carry = 1
The carry isn't accessed directly but used as a control structure by other operators, like jc (jump if the carry bit is set)

The BIOS also sets al to the number of sectors read, so always compare it to the expected number.


### Reflection
I had a lot of fun working on this project because it involved a large amount of research and a basic understanding of new topics just to get started. While we have worked with [**MIPS**](#background-and-definitions) before, working with x86 assembly was different in a lot of ways. It has more/different instructions and a different syntax. What I was accomplishing was the same, just the language was different. I still needed to access registers, move data around and use similar logic as with MIPS which made it go smoothly. Once I understood the format of a bootloader, how it works, and what its duties are, I was able to quickly build a basic bootloader in x86 assembly that printed text to the screen. While basic, I knew that I was on the right track, that I was able to call functions from other assembly files, and had my basic environment set up correctly for testing.

Overall I was happy with my project and accomplished more than I thought. I learned a lot about assembly languages, kernels, bootloaders, terminology, and computer architecture in general. I did not realize how many intermediate steps there were going to be when creating the bootloader. It wasn't as simple as, for example, "print to the screen." I had to create additional assembly files (mainly for code organization) and use more lines than I thought to get the job done. I was able to meet all of the requirements I set for myself in my project proposal. I did not complete my stretch deliverables but I plan to extend this project beyond class, finish my stretch goals and continue even further to create a basic shell for my kernel and hopefully even more interesting features.

#### Minimum Deliverables
- [x] x86 assembly that runs in a processor emulator.
- [x] Print a single line of text.
- [x] Describe areas where assembly languages are still used/required.

#### Planned Deliverables
- [x] Loads an x86 operating system kernel.
- [x] Create a simple kernel in C that prints a line of text to the window.

#### Stretch Deliverables
- [ ] Create a muli bootloader where the user can select from at least two different kernels to boot from.

I learned a lot from past projects in Computer Architecture especially when it came to scoping and planning my project. I feel like I did a good job at creating my proposal and my work plan. It was easy and simple to stick to my work plan because I put in a lot of thought before writing it. Since I had to think about each part of the project and all the steps I would have to take to complete my goals, the work plan helped keep me on track before any code was even written.

### References
http://www.cs.virginia.edu/~evans/cs216/guides/x86.html
https://software.intel.com/en-us/articles/introduction-to-x64-assembly
https://www.qemu.org/
http://www.linfo.org/kernel.html
http://mikeos.sourceforge.net/write-your-own-os.html#firstos
http://www.ctyme.com/rbrown.htm
https://techterms.com/definition/kernel
http://blog.ackx.net/asm-hello-world-bootloader.html
http://www.osdever.net/tutorials/view/writing-a-simple-c-kernel



### TEMP!


[**assembly**](#background-and-definitions)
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