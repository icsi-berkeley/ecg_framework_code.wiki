![(Diagram for System Architecture)](https://github.com/icsi-berkeley/framework_code/blob/master/docs/language_side.png)

This documentation is intended to describe the function and implementation of the four primary language-side components of the NLU system. 

# Core UI-Agent

The Core UI-Agent ([file](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/user_agent.py)) modulates input/output interactions with the user. The UI-Agent receives text/speech as input, and produces an n-tuple as output, which it sends to a Problem Solver. Like the Core Problem Solver, the UI-Agent subclasses the Core-Agent module ([file](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/user_agent.py)), declaring a channel name and subscribing to the "ProblemSolver" channel. This is how a line of communication is established between the language and action sides of the system.

Internally, the process of producing an n-tuple from text/speech input consists of several steps.
