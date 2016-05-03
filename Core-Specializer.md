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

The method then accomplishes two primary tasks:  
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
