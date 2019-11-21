**FlowR** is a .NET framework for building in-process flows based on a series of decoupled exchanges. It leverages the [MediatR](https://github.com/jbogard/MediatR) framework and dependency injection to enable flows to be defined in a declarative fashion. The result are flows that are straightfoward to test and produce comprehensive logging as standard.

# Farmyard Questions

As an example, we will implement the following flow, as represented by a flowchart:

![Farmyard Flowchart](https://github.com/andybalham/FlowR/blob/master/FlowR/Samples/TwentyQuestions/FlowDiagram.png)

We will approach this by creating the following request/response exchanges:

* A request to run the flow and a response to return the guess that was made
* A request to ask a question and a response to return the answer
* A request to venture a guess and a response to return the guess ventured

We will start 