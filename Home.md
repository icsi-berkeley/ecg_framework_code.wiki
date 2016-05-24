_Contact: For questions, contact <seantrott@icsi.berkeley.edu>_

To run the system, see [Scripts](https://github.com/icsi-berkeley/framework_code/wiki/Scripts). 

***

The [ecg_framework_code](https://github.com/icsi-berkeley/ecg_framework_code) repository contains code for the core modules of the general NLU system. These modules are all implemented to facilitate easy retargeting of the system to new application domains. Even without retargeting, the core modules function as an integrated starter application.

![(Diagram for System Architecture)](https://github.com/icsi-berkeley/framework_code/blob/master/docs/diagram.png)

These modules can be divided into three categories: language-side, action-side, and communication.

## Language-side

As a black box, the [language-side modules](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules) receive text/speech as input, and output an n-tuple. More specifically, a user types or speaks a statement, which is interpreted by a parser called the ECG Analyzer (Bryant 2008). This parser uses a grammar we’ve developed (called [Embodied Construction Grammar](https://github.com/icsi-berkeley/ecg_grammars/wiki)) which incorporates theories/representations from linguistics, and outputs a Semantic Specification (SemSpec). The Specializer crawls the SemSpec data structure, extracting relevant information for a given task, and produces an n-tuple. 

* [Core UI-Agent](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#core-ui-agent)
* [ECG Analyzer](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#ecg-analyzer)
* [Core ECG Grammar](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#core-ecg-grammar)
* [Core Specializer](https://github.com/icsi-berkeley/framework_code/wiki/Core-Specializer)

## Action-side

The [action-side modules](https://github.com/icsi-berkeley/framework_code/wiki/Core-Action-Modules) currently just include the Core Problem Solver. The action-side receives n-tuples from the language-side and carries out the specified task, which includes answering queries, executing commands, or modeling world states.

* [Core Problem Solver](https://github.com/icsi-berkeley/framework_code/wiki/Core-Action-Modules#problem-solver)

## Communication

The [Communication modules](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules) bridge the language and action sides of the system. Specifically, the n-tuple templates guide the Specializer in determining which information to extract from the SemSpec, and the Core-Agent/Transport modules establish a simple message-passing paradigm [by which n-tuples can be communicated between agents](ftp://ftp.icsi.berkeley.edu/pub/feldman/AI-HRI.pdf) (Trott, Appriou, Feldman, & Janin, 2015). 

* [Transport](https://github.com/icsi-berkeley/framework_code/wiki/Transport-Documentation)
* [Core Agent](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules#core-agent) 
* [N-tuple templates](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules#n-tuple-templates)






