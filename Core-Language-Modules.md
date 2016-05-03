![(Language-side modules)](https://github.com/icsi-berkeley/framework_code/blob/master/docs/language_side.png)

This documentation is intended to describe the function and implementation of the four primary language-side modules of the NLU system. As mentioned in the system overview, each of these "core" modules can be extended for a given domain, to fulfill any new tasks or requirements for an application. Hopefully, the language-side modules will not require too many changes; we foresee the primary **deltas** being new n-tuple templates for the Specializer, as well as new vocabulary and ontology items for the ECG Grammar. 

* [Core UI-Agent](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#core-ui-agent)
* [ECG Analyzer](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#ecg-analyzer)
* [Core ECG Grammar](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#core-ecg-grammar)
* [Core Specializer](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#core-specializer)

# Core UI-Agent

The Core UI-Agent ([file](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/user_agent.py)) modulates input/output interactions with the user. The UI-Agent receives text/speech as input, and produces an n-tuple as output, which it sends to a Problem Solver. Like the Core Problem Solver, the UI-Agent subclasses the Core-Agent module ([file](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/core_agent.py)), declaring a channel name and subscribing to the "ProblemSolver" channel. This is how a line of communication is established between the language and action sides of the system.

Internally, the process of producing an n-tuple from text input consists of several steps:

1. First, the text is input to the [ECG Analyzer](#ecg-analyzer). In the current implementation, this runs via Jython on a local server, and the UI-Agent connects to it through a proxy Analyzer.   
2. The ECG Analyzer uses an [ECG Grammar](#core-ecg-grammar) to parse the text input, and outputs a syntactic and semantic analysis (SemSpec).  
3. The UI-Agent then feeds the SemSpec to the [Core Specializer](#core-specializer), which uses n-tuple templates to determine which information from the SemSpec is relevant for a given application domain.   

## Relevant Methods

[**`output_stream(self, tag, message)`**](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/user_agent.py#L116-117)

Importantly, the Core UI-Agent interacts with the user with the _output_stream_ method. By default, this simply prints the MESSAGE to the Terminal/Bash window, prefaced by the TAG (e.g. "UI-AGENT"), but system integrators could easily subclass the UI-Agent and define a new mode of user interaction, such as speech or even a GUI. 

[**`prompt(self)`**](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/user_agent.py#L146-167)

This begins a loop wherein the UI-Agent continually prompts the user for input. This includes "control" input, like 'd' (for debug mode, which prints out n-tuples using the _output_stream_ method), and 'q' (which quits the system), but also normal language input, like "John ran into the room", or "Robot1, push the blue box 3 inches north!"

In the case of language input, the UI-Agent calls _process_input_, and if a valid JSON n-tuple is produced, it sends the n-tuple to the Problem Solver.

[**`process_input(self, msg)`**](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/user_agent.py#L94-114)

This is the main control method of the UI-Agent. It takes a String as input, which it feeds to the ECG Analyzer. The UI-Agent then passes the resulting SemSpec (or SemSpecs) to the Specializer, to produce an n-tuple, and returns a JSON-encoded version of the n-tuple.

[**`process_clarification(self, tag, msg, ntuple)`**](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/user_agent.py#L171-197)

This method is called when the Problem Solver requests clarification on an under-specified input, such as "the red box" when there are multiple red boxes. In this case, the UI-Agent prompts the user for more input, using the message sent back from the Problem Solver, e.g.:

`> which red box?`

The user's response is then parsed, specialized, and integrated back into the original n-tuple, which is then sent back to the Problem Solver. 

[**`callback(self, ntuple)`**](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/user_agent.py#L119-134)

All classes that inherit from the Core-Agent have a _callback_ method. When an Agent subscribes to a particular channel, it specifies that this _callback_ method should be called when messages are received on that channel. Multiple callbacks can be defined for different channels.

The Core UI-Agent defines only one callback method, which is used when it subscribes to the Problem-Solver channel. In the case of most n-tuples from the Problem Solver, the UI-Agent simply prints the encoded message to the screen using _output_stream_, such as:

`>> FED1_ProblemSolver: Sorry, I don't know what you mean by 'the purple box'.`

In the case of a request for clarification, the _process_clarification_ method is called.

# ECG Analyzer

The ECG Analyzer ([Bryant 2008](http://www1.icsi.berkeley.edu/~jbryant/bryantdissertation.pdf)) uses an ECG Grammar to produce a syntactic and semantic analysis of an utterance, called a Semantic Specification (SemSpec). Below is the SemSpec for the sentence "John saw the box"; note that the nested boxes with a red "S" denote schemas and their roles (the meaning pole), and the boxes with a green "C" denote constructional spans and their features. 

![(Sample SemSpec for "John saw the box")](https://github.com/icsi-berkeley/framework_code/blob/master/docs/semspec_see.png)

In terms of the underlying theory, this SemSpec contains the parameters to produce action or simulated action. Details of the parsing procedure are discussed in Bryant's dissertation, but for our purposes, the most important aspect is that the Analyzer does not change across applications - the same "core" Analyzer can be used for any purpose. 

Since the ECG Analyzer is written in Java, our system runs this via Jython on a local server, using a customized Analyzer class ([file](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/analyzer.py)). 

## Relevant methods

[**`parse(self, sentence)`**](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/analyzer.py#L94-122)

This returns a dictionary containing:  
1. _'parse'_: a list of potential parses, which are simplified versions of the SemSpec feature-structure  
2. _'costs'_: the unification cost for each of the above parses  
3. _'spans'_: the constructional spans, which can be used for coreference resolution  

[**`issubtype(self, typsystem, child, parent`**](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/analyzer.py#L145-152)

This returns a boolean if CHILD is a subtype of PARENT in the given TYPESYSTEM:

`>>> analyzer.issubtype("SCHEMA", "MotionPath", "Process")`  
`True`


# Core ECG Grammar

The Core ECG Grammar is a collection of constructions, schemas, and ontology items, which, once domain vocabulary is added, can be used to produce semantic analyses of text. The grammar is partitioned into "packages" according to particular grammatical and semantic categories. These packages can then be imported as needed for a given domain.

The grammars are found in the [ecg-grammars repository](https://github.com/icsi-berkeley/ecg_grammars) and much more information about ECG can be found in the [corresponding wiki](https://github.com/icsi-berkeley/ecg_grammars/wiki).

# Core Specializer

As described [here](https://www.icsi.berkeley.edu/pubs/ai/naturallanguage15.pdf) (Khayrallah, Trott, & Feldman 2015), the Specializer receives a SemSpec as input and produces an n-tuple as output. An n-tuple contains task-specific semantic information, is focused around action specifications (e.g., move, push, etc.) and their parameters, and functions as a shared communication language between all agents in our Natural Language Understanding system. In terms of implementation, n-tuples are JSON structures mapping shared keys to values.

Below is an n-tuple for the sentence "John saw the box."; note the similarities to the SemSpec above. 

![(N-tuple for the sentence "John saw the box.")](https://github.com/icsi-berkeley/framework_code/blob/master/docs/ntuple_see.png)

The Core Specializer uses [n-tuple templates](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules#n-tuple-templates) to determine which aspects of the SemSpec to extract. More information about the actual design of n-tuple templates can be found on the page describing the [Core Communication Modules](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules). This section is dedicated to describing the process by which the Core Specializer produces an n-tuple, and the methods used to do this.

The Core Specializer file can be found [here](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/core_specializer.py), and contains additional documentation on the methods.

Below is a description of the most important methods in the CoreSpecializer, as well as a walkthrough of how an n-tuple for the sentence "John saw the box.". ********

## Relevant methods

###[`specialize(self, fs)`](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/core_specializer.py#L151-180)

This is a bound (class) method that takes a SemSpec or "Feature-Structure" (fs) as input, and outputs an n-tuple. Of course, there is a considerable amount of processing that goes on between the call to specialize and the output of an n-tuple. 

First, the Core Specializer checks whether the SemSpec is an utterance with discourse information; if it's not (e.g., a sentence fragment like "the red box"), the Specializer calls _specialize_fragment_ (see below), and produces a fragmented n-tuple.

Otherwise, the Specializer identifies the "mood" of the utterance using Discourse information (e.g., "Declarative", "Imperative", etc.), identifies the corresponding [mood template](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules#mood-templates), then routes the "content" of the utterance to the _specialize_event_ method.

###[`specialize_event(self, content)`](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/core_specializer.py#L136-147)

This takes in an EventDescriptor as input, and produces an n-tuple describing that event. Again, this consists of multiple component steps, but at the highest level, the method identifies the corresponding template for the type of EventDescriptor using the [event templates](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules#event-templates). In most cases, this is a normal EventDescriptor, but in the case of conditional statements, it is a "ConditionalED". 

Then, for each key/value pairing in the event template, the Core Specializer calls _fill_value_ to fill in the template. 

###[`fill_value(self, key, value, input_schema)`](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/core_specializer.py#L268-310)

This is one of the most important methods in the Core Specializer, since it defines procedures by which the declarative templates can guide the Specializer's actions. The method takes as input a key name, the template value, and the schema to extract the information from. A series of conditions are then evaluated; the template value is investigated to determine how to represent the final output for this key in the n-tuple. The key, meanwhile, corresponds to the same-named role in the schema.

For example, if the key is "eventProcess", and the value is the dictionary...

`{'parameters': 'eventProcess'}`

...the CoreSpecializer knows to call the _fill_parameters_ method (see below) on the contents of the _eventProcess_ role.

If the key is "protagonist", and the value is the dictionary...

`{'descriptor': 'objectDescriptor'}`

...the CoreSpecializer knows to the call the _get_objectDescriptor_ method (see below) on the contents of the _protagonist_ role.


###[`fill_parameters(self, eventProcess)`](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/core_specializer.py#L208-231)

This method identifies the corresponding [parameter template](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules#parameter-templates) for the input _eventProcess_. Typically, these describe subtypes of the "Process" schema, but parameter templates can also be used for other schema families. If no corresponding template is found, a parent schema/template (such as "Process" for "MotionPath") is used.

The method then accomplishes two primary tasks:  .
1. **Fills in template**: For each item in the template, the method calls _fill_value_ (above).  
2. **Inverts pointers**: Additionally, the method also searches for modifiers of the _eventProcess_, such as adverbs or prepositional phrases (like "he ran for 2 hours"), inverts these pointers, and incorporates that information into the resulting n-tuple.

###[`get_objectDescriptor(self, item, resolving=False)`](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/core_specializer.py#L455-491)

This method identifies the corresponding [descriptor template](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules#descriptor-templates) (in this case, the objectDescriptor template). In our system, _objectDescriptors_ are general descriptions of referents in the SemSpec (an "RD", or "Referent Descriptor"). The Core Specializer has no world model, so it can't actually determine a real-world referent, but it can package the information in a simple, accessible way, so that the Problem Solver _can_ determine the real-world referent (or, in some cases, request clarification).

Besides simply filling in the values from the RD (ontological-category, givenness, gender, etc.), this method performs two key functions:  
1. **Pointer inversion**: it crawls the SemSpec and finds modifiers, such as adjectives or prepositional-phrases, that point to a given RD, and then incorporates this information into an objectDescriptor.  
2. **Referent resolution**: in the case of a pronoun or one-anaphora, the Core Specializer searches through its stack of previous referents, and attempts to unify the current objectDescriptor with a previous referent.

For example, "the red box" might output an objectDescriptor that resembles the following:  

`{color: red`   
` type: box,`  
`givenness: uniquelyIdentifiable`  
` number: singular}`

###[`specialize_fragment(self, fs)`](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/language/core_specializer.py#L70-91)

This specializes the SemSpec for a sentence fragment, such as "the red one", or another non-discourse utterance. The Core Specializer has procedures built in for the majority of the potential meanings in the core grammar. However, system integrators might want to subclass the Core-Specializer and extend this method to cover domain-specific meanings as well.



