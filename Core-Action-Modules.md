![(Core Action Modules)](https://github.com/icsi-berkeley/framework_code/blob/master/docs/problem_solver.png)

# Problem Solver

The desired functionality of a system will change considerably across applications; thus, the Core Problem Solver ([file](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/app/core_solver.py) defines a general interface, mode for unpacking and routing n-tuples, and sending n-tuples back to the UI-Agent, but does nothing with the unpacked n-tuples, other than printing them to the screen. Once an application is identified (E.g., MORSE, ROS, KARMA), the integrator can provide the bindings / API calls from the solver to the application. The simplest form of the solver will just unpack n-tuples and make API calls. A more complex solver will add functionality to the application (additional path planning, reasoning, etc.).

Importantly, the Core Problem Solver subclasses the [Core-Agent](https://github.com/icsi-berkeley/framework_code/wiki/Core-Communication-Modules#core-agent), meaning it can subscribe to channels with a callback function, and initializing the Agent resembles the following command:

`python core_solver.py ProblemSolver`

The Core Problem Solver does define a clean system by which n-tuples are received, unpacked, and routed -- the unpacking of an n-tuple mirrors its compositional construction.

## Key methods

### [callback(self, ntuple)](https://github.com/icsi-berkeley/framework_code/blob/master/src/main/nluas/app/core_solver.py#L66-67)

This is the callback method that the Core Problem Solver uses when it receives methods from the UI-Agent. 


## Synchronous vs. Asynchronous N-tuple Passing

By default, the Transport's callback system operates asynchronously -- when an n-tuple is received on a particular channel, the given callback method is executed immediately. 

However, certain applications may require that a condition be met before unpacking an n-tuple; potentially, if multiple Problem Solvers (Agents) are active and communicating with each other, they might like to coordinate their actions. We have provided [example code](https://github.com/icsi-berkeley/framework_code/tree/master/docs/examples) for this type of coordinated planning, including a [boss agent](https://github.com/icsi-berkeley/framework_code/tree/master/docs/examples/coord_boss.py) and a [worker agent](https://github.com/icsi-berkeley/framework_code/tree/master/docs/examples/coord_worker.py). 


