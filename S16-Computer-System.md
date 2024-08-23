Welcome to the Operating_Systems wiki!

# Introduction to S16 #
The _S16_ computer system is simulated by a program written in the C programming language. _S16_ features the _S16_ operating system _S16OS_ (incrementally developed over time by Professors Dr. Pam Fink and Dr. Art Hanna and their students) and the _S16_ computer hardware. 

The _S16_ assembly language used to write programs for the _S16_ platform and the assembler used to translate _S16_ assembly language programs into `.object` files and the collection of sample programs developed by Dr. Hanna to help his students learn how to use _S16OS_, _S16_ computer hardware, and _S16_ assembly language programming.

One of the primary motivations for the development of the _S16_ computer simulation is to provide the students with a reasonably-functional, but still relatively easy-to-understand, operating system that is also relatively easy-to-extend and relatively easy-to-use. This repository will contain a significant amount of non-trivial application programming using the _S16_ assembly language.

_S16OS_ already provides many __system service requests__ that the _S16_ application programmer can use to develop application programs. To request a system service, the _S16_ programmer must load general-purpose register `R15` with the service request parameter (when required) and then execute an SVC machine language instruction whose operand field specifies the system service request’s uniquely-identifying integer number. Most system service requests use general purpose registers—in particular `R15`—for __IN-parameter__ and/or __OUT-parameter__ passing and all system service requests use register `R0` for the service request’s return code.

# Description of the _S16/S16OS_ simulation #
_S16_ simulates a simple batch operating system _S16OS_ that supports __interactive text IO-only__ assembly language programs—no GUI on a simulated simple, RISC-like, 16-bit computer named _S16_. 

When launched, _S16_ accepts as input the first-name part of a __jobstream__ file name or the first-name part of an __object__ file name. 

_S16_ simulates the execution of the machine language instructions stored in a job’s code-segment until the job issues a `TERMINATE_PROCESS` or `ABORT_PROCESS` system service request or until the job causes a run-time exception that forces the CPU into the `HALT` state. Notice, _S16OS_ is multi-programmed which means that more than one job can be executing concurrently  (all jobs making progress at the same time, but only one job using the one CPU at any specific point in time); that is, more than one job can be on the ready queue when the CPU short-term scheduler (implemented by the _S16OS_ function `S16OS_CPUScheduler()`) makes its scheduling decisions.

# Flow-of-Control #
The following abbreviated flow-of-control of the `main()` function in the _S16_ simulation describes the order of calls to the simulation’s major _S16_ and _S16OS_ functions. References to functions named with the prefix “S16OS_” are to _S16OS_ functions

* Input a __jobstream__ file name or __object__ file name from the command line or from a prompt/input dialog with the user
* Determine the `WORKINGDIRECTORY` and the `S16DIRECTORY`
  * Open the trace file
  * Determine configuration settings (default settings can be overridden by `.config` file settings) and output the settings to the __trace__ file
  * Initialize the random-number generator, the _S16clock_, and the _S16_ computer hardware simulation
  * “Boot” (initialize) the _S16OS_ operating system (see _S16OS_ function `S16OS_GoToStartEntryPoint()` for details)
  * Load one or more job(s) into the job queue (see function `LoadJobs()` for details)
  * Execute _S16clock_ “tick” loop until the `S16` computer is `HALT`-ed 
    * Use the function `S16OS_ProcessNextClockTick()` to monitor jobs that are waiting on the _S16OS_ various queues for a specified _S16clock_ time or other specified condition to occur. 
    * Execute one hardware instruction (see function `Computer::ExecuteHWInstruction()`) “sandwiched” between calls to the functions `PreExecuteHWInstruction()` and `PostExecuteHWInstruction()` which are used to trace the _S16_ state changes effected by the simulated execution of the hardware instruction.
    * Use `Computer::PollDevicesForHWInterrupt()` to poll for asynchronous hardware interrupts requested by the various S16 hardware devices. The highest priority hardware interrupt that occurred since the previous S16clock “tick” (if any) is handled by the _S16OS_ function `S16OS_GoToHWInterruptEntryPoint()`.
    * Guards against infinite loops
* Un-initialize the S16 computer hardware
* Close the trace file