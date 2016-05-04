* [Transport](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules#transport)
* [Core Agent](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules#core-agent)
* [N-tuple Templates](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules#n-tuple-templates)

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

Optionally, the user can also designate a log-file and a log-level, in which to log errors or messages.

## Relevant methods

[**`read_templates(self, filename)`**](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/core_agent.py#L30-52)

This method reads in a JSON file from the given _filename_, and returns an OrderedDict of templates. Since a user can specify an inheritance hierarchy for templates, this method also updates a "child" with the key/value pairs of its "parent", unless a particular key/value pair is overridden. If a specified parent does not exist, the method raises a _TemplateException_, which should cause the program to quit (as this is almost certainly an error).

[**`callback(self, ntuple)`**](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/core_agent.py#L87-88)

Whenever a CoreAgent subscribes to a particular channel, it passes in a _callback_ method, which is called whenever the CoreAgent receives an n-tuple from that channel name. The CoreAgent defines a simple _callback_ method, which just prints out the received n-tuple. Both the UI-Agent and Problem Solver override this _callback_ method as part of their default behavior. Additional callbacks can be written for different purposes, and to subscribe to different channels. 

# N-tuple Templates

N-tuple templates serve two primary functions in our system:

1. **Declarative instructions**: While building an n-tuple, the templates act as declarative specifications for which aspects of the Semantic Specification the [Core Specializer](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#core-specializer) should extract, and give instructions on how the output should be formatted.  
2. **Shared semantics**: Templates are oriented towards particular tasks, and are shared between the Specializer and Problem Solver, which establishes a shared vocabulary and semantics between a human user and a robot agent (or other task).  

## Mood Templates

These are high level templates ([file](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/mood_templates.json)), which map the “mood” of a SemSpec onto a given template. The mood corresponds to a given predicate_type. 

For example, a Yes/No question like "is the green box near the blue box?" will match to the ["yn_question" template](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/mood_templates.json#L17-21).

## Event Templates

These are also high level templates ([file](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/event_templates.json)), which correspond roughly to the Event-Descriptor schemas in ECG. They include event-features (such as modality information like “can”, temporal information like duration and telicity, and whether or not an event is negated), as well as other embedded templates, which are either Parameter Templates, Descriptor Templates, or more event templates. For example, a conditional command like “Robot1, if the box near the green box is red, push it south, otherwise push it north!” would correspond to the [conditional EventDescriptor template](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/event_templates.json#L3-8)

The portions of the sentence would map roughly as follows:  
`condition: {the box near the green box is red}`  
`conclusion: {push it south}`  
`alternative: {push it north}`  
`complexKind: conditional`  
`conditionalValue: bounded`

Of course, the contents of the condition/conclusion/alternative roles will also be encoded via n-tuples, using the _parameter templates_ (see below). 

## Parameter Templates

These templates ([file](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/parameter_templates.json)) correspond roughly to Process schemas in ECG, though importantly, non-Process schemas can be described here, such as schemas/frames for concepts like Possession or Spatial-Relations. For each entry in a parameter template, such as the Core Specializer calls _fill_value_.

A simple example is the ["Perception" template](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/parameter_templates.json#L55-57), which is used for sentences like "John saw the house." Here, we see that it inherits all the roles from ["Process"](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/parameter_templates.json#108-111), and adds a role for _content_ (e.g., the object of perception).

## Descriptor Templates

These templates are ways of describing referents, locations, etc., so that the Problem Solver can identify the actual referent. Language is always under-specified, and the “meaning” of a SemSpec is only realized through context and simulation. While the Specializer can identify that the human was referring to “the box”, it has no way of knowing which box the human is referring to; this is the Problem Solver’s job.

For example, an object-descriptor includes information from the RD schema (such as ontological-category, gender, number, etc.), but also includes information encoded elsewhere in the SemSpec, such as in a Modification schema. The [template](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/descriptors.json# 3-23) defines the list of RD entries to include, as well as a list of acceptable pointers or modifiers of that RD to incorporate into the descriptor.

See the documentation on the [get_objectDescriptor method](https://github.com/icsi-berkeley/framework_code/wiki/Core-Specializer#get_objectdescriptorself-item-resolvingfalse) for more information.

## Template Guidelines

The Core Specializer uses the [fill_value method](https://github.com/icsi-berkeley/framework_code/wiki/Core-Specializer#fill_valueself-key-value-input_schema) to fill a particular entry in a template. By default, there are several types of declarative instructions that the Core Specializer can already handle. These template _types_ should be general enough so that _fill_value_ doesn't need to be overridden, though new templates themselves will certainly be needed in new applications.

**Note**: A template can subclass another template using the formalism:

`parents: ['PARENT1', 'PARENT2', ...]`

All of the key/value pairs from each parent are added, in order, to the child template, unless that key already exists in the child. If a named parent does not exist, an exception is thrown. 

### Methods

`state: {method: get_state}`

This calls the _get_state_ method on the contents of the _state_ role. More generally, this is expressed as:

`{ROLE}: {method: {METHOD_NAME}}`

### Descriptors

`protagonist: {descriptor: objectDescriptor}`

This calls the _get_objectDescriptor_ method on the contents of the _protagonist_ role. More generally, this is expressed as:

`{ROLE}: {descriptor: {DESCRIPTOR_TYPE}}`

**Note**: One nice thing about the descriptor procedure is that new descriptors can be defined (e.g., "robotDescriptor"), without changing the _fill_value_ method; the user would just have to define a new method, called _get_robotDescriptor_.

**Note 2**: Additionally, "default" values can be added to a descriptor, e.g.:

`protagonist: {descriptor: objectDescriptor, default: {type: robot}}`

If no information is found from the SemSpec, the default value is used.

### Parameters

`eventProcess: {parameters: eventProcess}`

This calls the _fill_parameters_ method on the "eventProcess" role. This allows the Core-Specializer to represent the compositionality and nesting that is present in the SemSpec. More generally:

`ROLE: {parameters: {ROLE}}`

### Events

`condition: {eventDescription: condition}`

This calls the _specialize_event_ method on the "condition" role. Again, this allows the Core-Specializer to represent the compositionality and nesting that is present in the SemSpec. More generally:

`ROLE: {eventDescription: {ROLE}}`

### Values / Fillers

`actionary: actionary`

Finally, the Core Specializer can simply extract the _type_ or _value_ of a role. This is usually the _ontology value_ (e.g., _@run_), but it can also include Strings ("Declarative") or scalar-values (.5).

More generally, this is expressed as:

`ROLE: ROLE`