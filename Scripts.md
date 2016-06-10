Although the [framework_code repository](https://github.com/icsi-berkeley/framework_code) is not linked to any particular application, users can still run the integrated system, with the only "action" being the Problem Solver printing out n-tuples. 

**NOTE**: If you're interested primarily in viewing Semantic Specifications produced by the ECG Analyzer, the [ECG Workbench](https://github.com/icsi-berkeley/ecg_workbench_release) has a nice graphical visualization; instructions on viewing this can be found [here](https://github.com/icsi-berkeley/ecg_workbench_release/wiki/Viewing-SemSpecs). 

# System Requirements

The system has been tested on OSX and Linux environments.

The following packages are required:

* [Python (versions 2.7 and up should work)](https://www.python.org/)
* [Pyre](https://github.com/zeromq/pyre), a python port of [Zyre](https://github.com/zeromq/zyre): use `pip install https://github.com/zeromq/pyre/archive/master.zip`
* [Jython](http://www.jython.org), python for the java platform
* [Six](https://pypi.python.org/pypi/six), a python package for python 2/3 compatibility.

You will also need the following repository from GitHub:

* [ecg-grammars](https://github.com/icsi-berkeley/ecg-grammars)
     * **Note**: the `analyzer.sh` script assumes this is installed in the same directory as `framework_code`

**Note**: Once you clone the repository, you'll also want to set your `PYTHONPATH` in your `bash_profile` to point to:

`{INSTALL_PATH}/framework_code/src/main`


# Initializing the Analyzer

The ECG Analyzer can be run with Python via Jython. The `analyzer.sh` script runs the Analyzer using, by default, the `research` grammar.

**Bash**:  
`sh analyzer.sh`  
OR  
`./analyzer.sh`

If all goes well, you should see the following lines on Terminal:

`Jython {information about your Jython installation)`  
`[Java HotSpot(TM) 64-Bit Server VM (Oracle Corporation)]`  
`Analyzer ready...`

# Visualizing N-tuples

If you're only interested in visualizing n-tuples, and not performing a "smoke test" of the system's end-to-end communication, you can run a debugging tool called the `N-tuple Visualizer`. Once the ECG Analyzer is running, open up a new Terminal tab in the same directory, then run:

`./ntuples.sh`

This runs the `CoreSpecializer` and a proxy of the `Analyzer`, which communicates with the Jython Analyzer via a local server. You can visualize n-tuples for sentence fragments or whole sentences:

`> the box `  
`{givenness: uniquelyIdentifiable`  
` number: singular`  
` type: box}`

Try out different sentences, like _John saw the box_ or _John pushed the box into the room_. If the Analyzer is unable to parse the utterance, you'll get an error resembling the following:

`<Fault: No parse found for: 'John created the box into the room'>`

For more information on which sentences should parse, see the [ECG grammar documentation](https://github.com/icsi-berkeley/ecg_grammars/wiki/Core-Grammar:-Content-and-Partitioning).

# End-to-End System

To run the entire end-to-end system (the UI-Agent and the Problem Solver), use the following command:

`./setup.sh`

This will input language to the [UI-Agent](https://github.com/icsi-berkeley/framework_code/wiki/Core-Language-Modules#core-ui-agent), which outputs an n-tuple produced by the Specializer (as seen above). If the intent or "mood" of the n-tuple is identified (`command`, `assertion`, `query`, etc.), it is sent to the [Problem Solver](https://github.com/icsi-berkeley/framework_code/wiki/Core-Action-Modules) using the [communication modules](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules). The `CoreProblemSolver` then prints out the key features of the n-tuple. 