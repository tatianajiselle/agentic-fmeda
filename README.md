# Agentic FMEDA Skill
My husband an I spent our friday night working on this skill. He is an electrical engineer who is working on failure testing multiple eletrical components. I dont speak EE and he doesn't write algorithms, but together, we were able to find common language and create a parent and child skill (parent orchestrates, child batches and parallelizes) to accurately context engineer only the critical safety components and their data sheets on a small, batched per agent basis.

The results of this skill was 97% accuracy in filling out the datasheets.

The parent skill ends with *_run. You call this skill and it calls its inner skill (: Go ahead and take a look at em!

This image is the one we used to create the algorithm, after he drew out the process on a sheet and how each box relates to each other. I then talked through it with him and wrote the (admittedly messy) algorithm, which we then wrote into the skill.
![Pipeline](images/pipeline.jpg)

This was the second part of the algorithm, the latency failure effects, and how they relate to the first failure effects. We needed a second picture and called them "watchdog compoennts" since they provide observability into the board level chips.
![Watchdog mapping](images/watchdog-mapping.jpg)
