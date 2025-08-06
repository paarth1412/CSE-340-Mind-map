# Chapter 1: Introduction — Getting to Know the OS

## What is an Operating System?
- A mediator between user and hardware
- Think of it as the “manager” running your computer behind the scenes

## User vs System View
- User View: Interface you interact with (e.g., your laptop, phone screen)
- System View: OS is a resource allocator and controller for hardware

## Basic Computer System Components
- CPU: Brain of the computer
- Memory: Where data is temporarily stored
- I/O Devices: Keyboard, mouse, printer, etc.
- All connected via a system bus

## Interrupts
- OS reacts to events (like pressing a key or receiving data)
- Makes the system more responsive

## System Architecture
- Single-core vs Multi-core processors
- NUMA systems (memory is local to each processor)

## Operating System Operations
- Handles everything from I/O to memory
- Switches between user mode and kernel mode for safety and control

## Resource Management
- The OS allocates CPU time, memory, files, and I/O devices

## Security & Protection
- Prevents programs/users from interfering with each other’s data

## Virtualization
- Simulates hardware (e.g., VirtualBox, Docker)

## Distributed Systems
- Multiple computers working together (like Google’s servers)

## Kernel Data Structures
- Lists, trees, queues – used internally to manage processes, memory, etc.

## Computing Environments
- Traditional PCs, Mobile systems, Cloud computing
- OS adapts to different needs (gaming laptop vs Android phone)

## Free & Open Source OS
- Examples: Linux, FreeBSD
- You can inspect or even modify the source code


# Chapter 2: OS Structures — What’s Inside the Box?

## What Services Does an OS Provide?
- Program execution
- I/O operations
- File & device management
- Error detection
- Communication

## User & OS Interface
- CLI (Command Line): Powerful but text-based
- GUI (Graphical Interface): Visual, user-friendly (e.g., Windows, macOS)

## System Calls
- The “requests” apps make to the OS to get things done
- Types:
  - Process control
  - File operations
  - Device operations
  - Communication
  - Information maintenance

## System Services
- Additional tools provided to users (like file management, compilers)

## Linkers & Loaders
- Turn compiled code into executable files and load them into memory

## Why Apps Are OS-Specific
- Each OS has unique system calls, drivers, and interfaces

## Design & Implementation
- OS built using C or Assembly
- Two key concepts:
  - Policy: What will be done
  - Mechanism: How it’s done

## OS Structures
- Monolithic: One big kernel (e.g., traditional Linux)
- Layered: Built in hierarchical layers (e.g., THE system)
- Microkernel: Minimal core, more runs in user space (e.g., QNX)
- Modular: Like plug-ins (modern Linux kernel)

## Booting the System
- The OS gets loaded into memory after you power on
- Involves bootloader (like GRUB on Linux)

## OS Debugging
- Helps developers find issues in the OS
- Tools like BCC used in Linux for low-level debugging
