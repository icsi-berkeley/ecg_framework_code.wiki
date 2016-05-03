![(Diagram for System Architecture)](https://github.com/icsi-berkeley/framework_code/blob/master/docs/communication_modules.png)

The [language](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules) and action modules are bridged by shared action protocols we call n-tuples. Both the Problem Solver and Specializer have access to n-tuple templates, which are JSON structures oriented towards particular tasks, action, and information retrieval. The Specializer uses information from the SemSpec to fill in a template; the filled-in template is called an n-tuple. This is then transported over a network to the Problem Solver.

# Transport

See the [Transport documentation](https://github.com/icsi-berkeley/framework_code/wiki/Transport-Documentation) for more information. 

# Core Agent

The [Core Agent](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/core_agent.py) defines a class that has the ability to send and receive n-tuples. Both the [Core UI-Agent](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#core-ui-agent) and the [Core Problem Solver](https://github.com/icsi-berkeley/framework_code/wiki/Core-Action-Modules#problem-solver) subclass the Core Agent.

A Core Agent is designed to be easy to initialize. The only required argument is the desired name of the channel, e.g.:

`python core_agent.py Agent1`

The above command would create a CoreAgent with a channel name of "Agent1". All CoreAgents have a [Transport object](https://github.com/icsi-berkeley/framework_code/wiki/Transport-Documentation) as a field  attribute, as well as:
* Name ("Agent1")  
* Federation (by default, this is set to "FED1")  
* Address (the concatenation of a federation and a name, such as "FED1_Agent1")

The _federation_ is an important attribute, since it helps avoid potential name collisions, in the event of running multiple same-named agents on the same network. The federation can be set with an environment variable, e.g.:

`export $ECG_FED=FED1`

# N-tuple Templates

N-tuple templates serve two primary functions in our system:

1. **Declarative instructions**: While building an n-tuple, the templates act as declarative specifications for which aspects of the Semantic Specification the [Core Specializer](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#core-specializer) should extract, and give instructions on how the output should be formatted.  
2. **Shared semantics**: Templates are oriented towards particular tasks, and are shared between the Specializer and Problem Solver, which establishes a shared vocabulary and semantics between a human user and a robot agent (or other task).  

