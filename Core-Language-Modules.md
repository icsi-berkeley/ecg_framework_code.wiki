![(Diagram for System Architecture)](https://github.com/icsi-berkeley/framework_code/blob/master/docs/language_side.png)

This documentation is intended to describe the function and implementation of the four primary language-side components of the NLU system. As mentioned in the system overview, each of these "core" components  

# Core UI-Agent

The Core UI-Agent ([file](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/user_agent.py)) modulates input/output interactions with the user. The UI-Agent receives text/speech as input, and produces an n-tuple as output, which it sends to a Problem Solver. Like the Core Problem Solver, the UI-Agent subclasses the Core-Agent module ([file](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/user_agent.py)), declaring a channel name and subscribing to the "ProblemSolver" channel. This is how a line of communication is established between the language and action sides of the system.


Internally, the process of producing an n-tuple from text input consists of several steps:

1. First, the text is input to the [ECG Analyzer](#ecg-analyzer). In the current implementation, this runs via Jython on a local server, and the UI-Agent connects to it through a proxy Analyzer.   
2. The ECG Analyzer uses an [ECG Grammar](#core-ecg-grammar) to parse the text input, and outputs a syntactic and semantic analysis (SemSpec).  
3. The UI-Agent then feeds the SemSpec to the [Core Specializer](#core-specializer), which uses n-tuple templates to determine which information from the SemSpec is relevant for a given application domain.   

Importantly, the Core UI-Agent 


# ECG Analyzer

The ECG Analyzer ([Bryant 2008](http://www1.icsi.berkeley.edu/~jbryant/bryantdissertation.pdf))

# Core ECG Grammar



# Core Specializer


