The [DelfiPQCore](https://github.com/DelfiSpace/DelfiPQcore) was initially planned as a simple group of helper functions but has gradually evolved into a simple and light-weight satellite operating system.

<img align="right" width="200" alt="Operating System Overview" src="https://raw.githubusercontent.com/wiki/DelfiSpace/DelfiPQcore/images/OSOverview.svg?sanitize=true">

# Initialize Hardware

This step should initialize the critical hardware components of the module. This ranges from general hardware in the [MCU](https://github.com/DelfiSpace/Delfi-PQ/wiki/Microcontroller), such as initializing the clocks and busses, to specific hardware for this module, such as current sensors.

# Execute Bootloader Routine
One of the core features of the software is the possibility to load different software versions from the flash memory of the [MCU](https://github.com/DelfiSpace/Delfi-PQ/wiki/Microcontroller). The specific workflow of the [OTA Software Update](https://github.com/DelfiSpace/DelfiPQcore/wiki/Over-The-Air-Software-Update) and the bootloader are discussed in a later section.

# Get Hardware Status

As soon as possible in the startup routine, critical hardware status indicators should be collected and stored. These critical status indicators include the reset status (the reason for the last reboot) and possible clock faults.

# Task Execution Routine

After the operating system has completed it’s boot steps it starts a continuous task execution routine, which can be considered a simple non-preemptive, non-prioritized, linear scheduler ([Round Robin](https://en.wikipedia.org/wiki/Round-robin_scheduling)). This is discussed further in a later section.

# Tasks & Services

After the operating system is started, tasks can be executed. Any processing/data collection or any other action executed by the device is preferably described as a [Task](https://github.com/DelfiSpace/DelfiPQcore/blob/master/Task.cpp). A task consists of:
* an _Initializer Function_, a function executed once during the initialization of the Scheduler ([Task Manager](https://github.com/DelfiSpace/DelfiPQcore/blob/master/TaskManager.cpp)), 
* a _User Function_, the function executed every Iteration of the [Task](https://github.com/DelfiSpace/DelfiPQcore/blob/master/Task.cpp). 

Lastly, the task has an _Execution Flag_, raising this flag will tell the [Task Manager](https://github.com/DelfiSpace/DelfiPQcore/blob/master/TaskManager.cpp) that this [Task](https://github.com/DelfiSpace/DelfiPQcore/blob/master/Task.cpp) is ready for execution. If the _Execution Flag_ is not raised, the Task will not be executed and ‘skipped’ by the [Task Manager](https://github.com/DelfiSpace/DelfiPQcore/blob/master/TaskManager.cpp). The _Execution Flag_ can be raised either externally by another task or using any interrupt routine, this action will henceforth be called ‘notifying’ a [Task](https://github.com/DelfiSpace/DelfiPQcore/blob/master/Task.cpp).

# PeriodicTasks

Some tasks will require periodic execution, and there might not be any clear external trigger available to notify such tasks (such as a Telemetry collection Task). Such a [Task](https://github.com/DelfiSpace/DelfiPQcore/blob/master/Task.cpp) can be defined as a [PeriodicTask](https://github.com/DelfiSpace/DelfiPQcore/blob/master/PeriodicTask.cpp), these tasks include another parameter which contains the required amount of ‘counts’ for the task to be notified (currently, 1 ‘count’  is approximately 0.1 second ). An external object, the [PeriodicTaskNotifier](https://github.com/DelfiSpace/DelfiPQcore/blob/master/PeriodicTaskNotifier.cpp), will notify the period tasks assigned to it using an interrupt routine.


