# Overview
In this example we are going to create a console application that asks the user a series of questions and then guesses at the answer. It isn't going to be very smart with its answers, but I hope it demonstrates how to build up a flow from activities and how both can be tested quite separately.

The application is going to follow the flowchart below:

<img src="https://github.com/andybalham/FlowR/blob/master/FlowR/Samples/TwentyQuestions/FlowDiagram.png" width="640">

# Implementation

## Overview
The flow is made up of a hierarchy of requests and responses. At the top level, we make a request for a series of questions and get a response containing a guess. Within that request, we will have requests to ask the questions and responses with the answers. The flow will then branch depending on the answer given. Finally, there will be a request to make a guess and a response containing that guess.

Where I refer to an exhange, I am referring to a request/response pair.

## Exchanges

## Twenty Questions
The top-level exchange initiates the flow and returns the eventual guess made. Each FlowR request must subclass `FlowActivityRequest` and specify the response class.

```csharp
    public class TwentyQuestionsRequest : FlowActivityRequest<TwentyQuestionsResponse>
    {
    }

    public class TwentyQuestionsResponse : FlowResponse
    {
        public string Guess { get; set; }
    }
```

## Question
The question exchange is a little more interesting. The request takes a string which contains the question to ask, e.g. 'How many legs' and an array of answers, e.g. '[Y]es' and '[N]o'. The response just contains the answer that was selected. 

```csharp
    public class QuestionRequest : FlowActivityRequest<QuestionResponse>
    {
        public string Question { get; set; }

        public string[] Answers { get; set; }
    }

    public class QuestionResponse
    {
        public string Answer { get; set; }
    }
```

### Guess
The guess exchange may seem a trifle odd at first glance, as both the request and response contain the same property. The request contains the guess to be made and the response will mirror this back to the flow, so that it can be returned from the flow itself.

```csharp
    public class GuessRequest : FlowActivityRequest<GuessResponse>
    {
        public string Guess { get; set; }
    }

    public class GuessResponse
    {
        public string Guess { get; set; }
    }
```

## Flow
With the exchanges defined, we can start building the flow. This is done by subclassing `FlowHandler` and specifying the request and response types. The minimum implementation is shown below:

```csharp
    public class TwentyQuestionsHandler : FlowHandler<TwentyQuestionsRequest, TwentyQuestionsResponse>
    {
        public TwentyQuestionsHandler(IMediator mediator) : base(mediator)
        {
        }

        public override FlowDefinition GetFlowDefinition()
        {
            return new FlowDefinition();
        }
    }
```

The constructor takes an `IMediator` instance and passes it to the base class. This is used behind the scenes to despatch the requests created.

The next thing to do is to start adding activities to our flow. First up we need to ask whether the creature in question has legs or not. This is done as follows:

```csharp
    return new FlowDefinition()

        .Do("AskHasLegs", new FlowActivityDefinition<QuestionRequest, QuestionResponse>()
            .SetValue(req => req.Question, "Does it have legs")
            .SetValue(req => req.Answers, new[] { "[Y]es", "[N]o" })
            .BindOutput(res => res.Answer, "HasLegs"))
```

`Do` indicates that an activity is to be performed. This is followed by the name of the activity, which must be unique within a flow, and the activity definition. The definition specifies how the request values are populated and how the response values are stored in the flow values.

The `SetValue` method is used to set design-time values, i.e. the value will not be bound to any flow value at runtime. The `BindOutput` method is used to specify what to do with the response values. In this case, we are saying to store the answer in a flow value called 'HasLegs'. 

When a flow executes, the flow values dictionary is first initialised to contain the values specified in the flow request. As the flow proceeds, the flow values are added to and overrwritten by the response values.

Now we have an answer in the flow values, we need to make decision based on it. This is done via a `FlowValueDecision` as follows:

```csharp
    return new FlowDefinition()

        .Do("AskHasLegs" /* ... */)

        .Check("HasLegs", FlowValueDecision<string>.NewDefinition()
            .BindInput(req => req.SwitchValue, "HasLegs"))
        .When("Y").Goto("AskLegCount")
        .When("N").Goto("AskHasScales")
        .Else().Unhandled()
```

`Check` indicates that we want to branch based on the current flow values. We use a static method on the core class `FlowValueDecision` to create a decision definition that we can customise. In this case, we bind the the `SwitchValue` property to the flow value for 'HasLegs'. This value will have been set by the previous step.

We then specify how we want to branch using `When` and `Goto`, with the 'Gotos' referring to steps yet to come. We finish the decision with an `Else().Unhandled()`. This ensures that an exception occurs if neither 'Y' nor 'N' is found.

This pattern is then repeated for each question, until we get to the point where we are going to guess:

```csharp
    return new FlowDefinition()

        /* ... */

        .Check("HasScales", FlowValueDecision<string>.NewDefinition()
            .BindInput(req => req.SwitchValue, "HasScales"))
        .When("Y").Goto("GuessSnake")
        .When("N").Goto("GuessWorm")
        .Else().Unhandled()
```

For each guess, we add a definition, specifying the erudite guess in question. Each guess activity is following by an `End` which indicates the flow finishes.

```csharp
        .Do("GuessSnake", new FlowActivityDefinition<GuessRequest, GuessResponse>()
            .SetValue(req => req.Guess, "Snake"))
        .End()
```

At the end of a flow, the flow response is bound to the current flow values. The default behaviour is to use the name of the response properties. In this case, the `Guess` property is bound to the flow value 'Guess' set by the `GuessResponse`.