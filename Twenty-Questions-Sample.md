# Overview
This sample is a console application that asks the user a series of questions and then guesses at the answer. It isn't very smart with its answers, but I hope it demonstrates how to build up a flow from activities and how the flow can be tested separately from the activities.

The application is going to follow the flowchart below:

<img src="https://github.com/andybalham/FlowR/blob/master/FlowR/Samples/TwentyQuestions/FlowDiagram.png" width="640">

# Implementation

## Overview
The flow is made up of a hierarchy of requests and responses. At the top level, we make a request for a series of questions and get a response containing a guess. Within that request, we will have requests to ask the questions and responses with the answers. The flow will then branch depending on the answer given. Finally, there will be a request to make a guess and a response containing that guess.

Where I refer to an exhange, I am referring to a request/response pair.

## Exchanges

### Twenty Questions Exchange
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
The full source can be found [here](https://github.com/andybalham/FlowR/blob/master/FlowR/Samples/TwentyQuestions/TwentyQuestionsCore/TwentyQuestionsRequest.cs).

### Question Exchange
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
The full source can be found [here](https://github.com/andybalham/FlowR/blob/master/FlowR/Samples/TwentyQuestions/TwentyQuestionsCore/QuestionRequest.cs)

### Guess Exchange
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
The full source can be found [here](https://github.com/andybalham/FlowR/blob/master/FlowR/Samples/TwentyQuestions/TwentyQuestionsCore/GuessRequest.cs)

## Flows
With the exchanges defined, we can build and test the flow. 

### Flow Build
This is done by subclassing `FlowHandler` and specifying the request and response types. The minimum implementation is shown below:

```csharp
    public class TwentyQuestionsHandler : FlowHandler<TwentyQuestionsRequest, TwentyQuestionsResponse>
    {
        public TwentyQuestionsHandler(IMediator mediator) : base(mediator)
        {
        }
    }
```

The constructor takes an `IMediator` instance and passes it to the base class. This is used behind the scenes to despatch the requests created.

The next thing to do is to start adding activities to our flow. First up we need to ask whether the creature in question has legs or not. This is done by overriding the `ConfigureDefinition` base method and adding activities and decisions:

```csharp
protected override void ConfigureDefinition(FlowDefinition<TwentyQuestionsRequest, TwentyQuestionsResponse> flowDefinition)
{
    flowDefinition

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

The full source can be found [here](https://github.com/andybalham/FlowR/blob/master/FlowR/Samples/TwentyQuestions/TwentyQuestionsCore/TwentyQuestionsRequest.cs).

### Flow Test

The first test we can do to our flow is to validate it. That is, get FlowR to perform various checks such as whether all activities can be reached and that they have unique names. This is achieved by registering the assembly with your IoC container and sending a `FlowValidationRequest`. The response will contain any errors grouped by requset. This can be wrapped up in a unit test as follows:

```csharp
    [Fact]
    public async void TwentyQuestionsRequest_is_valid_flow()
    {
        var serviceCollection =
            new ServiceCollection()
                .AddMediatR(typeof(FlowValidationRequest).Assembly)
                .AddMediatR(typeof(TwentyQuestionsHandler).Assembly);

        using (var serviceProvider = serviceCollection.BuildServiceProvider())
        {
            var mediator = serviceProvider.GetService<IMediator>();

            var response = await mediator.Send(new FlowValidationRequest());

            Assert.Empty(response.Errors);
        }
    }
```
In order to instantiate the handler and get the definition, we use the the Microsoft IoC implementation to obtain an `IMediator` implementation to pass to the handler constructor. Once we have instantiated the handler, it is a simple matter of getting the definition and calling the `Validate` method on it.

Once we are happy that our flow is valid, we can look at seeing if it will run as expected. We can do this, as FlowR lets you mock any activity in a flow by name. This is done by instantiating and passing in a `FlowContext` instance that is configured with the mock activities.

```csharp
    var flowContext = new FlowContext()
        .MockActivity<QuestionRequest, QuestionResponse>(
            "AskHasLegs", req => new QuestionResponse { Answer = "Y" })
```

In this example, we are mocking the activity 'AskHasLegs' and returning the answer 'Y'. As we are using request and responses rather than interfaces, there is no need to using a mocking framework or other mechanism.

With this approach, it is possible to create a single xUnit theory that verifies all possible paths through the flow.

```csharp
    [Theory]
    [InlineData("Y", "4", "Y", "", "", "Horse")]
    [InlineData("Y", "4", "N", "", "", "Cat")]
    [InlineData("Y", "2", "", "N", "", "Farmer")]
    [InlineData("Y", "2", "", "Y", "", "Duck")]
    [InlineData("N", "", "", "", "Y", "Snake")]
    [InlineData("N", "", "", "", "N", "Worm")]
    public void TwentyQuestions_returns_expected_guess(
        string hasLegsAnswer, string legCountAnswer, string eatsHayAnswer, string canFlyAnswer, string hasScalesAnswer, 
        string expectedGuess)
    {
        var serviceCollection =
            new ServiceCollection()
                .AddMediatR(typeof(TwentyQuestionsRequest).Assembly);

        using (var serviceProvider = serviceCollection.BuildServiceProvider())
        {
            var flowContext = new FlowContext()
                .MockActivity<QuestionRequest, QuestionResponse>(
                    "AskHasLegs", req => new QuestionResponse { Answer = hasLegsAnswer })
                .MockActivity<QuestionRequest, QuestionResponse>(
                    "AskLegCount", req => new QuestionResponse { Answer = legCountAnswer })
                .MockActivity<QuestionRequest, QuestionResponse>(
                    "AskEatsHay", req => new QuestionResponse { Answer = eatsHayAnswer })
                .MockActivity<QuestionRequest, QuestionResponse>(
                    "AskCanFly", req => new QuestionResponse { Answer = canFlyAnswer })
                .MockActivity<QuestionRequest, QuestionResponse>(
                    "AskHasScales", req => new QuestionResponse { Answer = hasScalesAnswer })
                .MockActivity<GuessRequest, GuessResponse>(
                    req => new GuessResponse { Guess = req.Guess });

            var mediator = serviceProvider.GetService<IMediator>();

            var response =
                mediator.Send(new TwentyQuestionsRequest { FlowContext = flowContext })
                    .GetAwaiter().GetResult();

            Assert.Equal(expectedGuess, response.Guess);
        }
    }
```

By creating `FlowContext` extension methods for each request, the test code can be simplified further. See [here](https://github.com/andybalham/FlowR/blob/master/FlowR/Samples/TwentyQuestions/TwentyQuestionsTest/FlowTests.cs) for the result.

The sample also includes a [test](https://github.com/andybalham/FlowR/blob/master/FlowR/Samples/TwentyQuestions/TwentyQuestionsTest/DiscoveryTests.cs) that discovers all flows defined in an assembly and returns meta-data about them. This meta-data can be used to output diagrams of the flows in [DOT Language](https://graphviz.gitlab.io/_pages/doc/info/lang.html), which can then be rendered by tools such as [GraphViz](https://graphviz.org/). The flowchart that started this page was generated directly from the code using this test.

## Activities
The activities are implemented by creating handler classes that implement the MediatR `IRequestHandler` interface for the request and response classes. This requires the class to implement a `Handle` method that receives a request instance and returns a response. In order to facilitate easier testing and also to demonstrate how services are injected into activities, the sample defines an `IConsoleService` for use by the activities.

### Question Handler
The question handler uses an injected [`IConsoleService`](https://github.com/andybalham/FlowR/blob/master/FlowR/Samples/TwentyQuestions/TwentyQuestionsCore/IConsoleService.cs) implementation to output the question and possible answers to the user. It then reads the user's input and loops round until a valid option was selected. This option is then return in the response.

```csharp
    public class QuestionHandler : IRequestHandler<QuestionRequest, QuestionResponse>
    {
        private readonly IConsoleService _console;

        public QuestionHandler(IConsoleService console)
        {
            _console = console ?? throw new ArgumentNullException(nameof(console));
        }

        public Task<QuestionResponse> Handle(QuestionRequest request, CancellationToken cancellationToken)
        {
            _console.WriteLine($"{request.Question}?");
            _console.WriteLine(string.Join(", ", request.Answers));

            var options =
                new HashSet<string>(request.Answers.Select(a =>
                    Regex.Match(a, "\\[(?<answer>[^]])\\]").Groups["answer"].Value.ToUpper()));

            var answer = _console.ReadLine()?.ToUpper();

            while (!options.Contains(answer))
            {
                _console.WriteLine(string.Join(", ", request.Answers));
                answer = _console.ReadLine()?.ToUpper();
            }

            return Task.FromResult(new QuestionResponse { Answer = answer });
        }
    }
```

### Guess Handler
The guess handler uses an injected `IConsoleService` implementation to output the guess to the user. A response is then return with the guess and so added to the flow values.

```csharp
    public class GuessHandler : IRequestHandler<GuessRequest, GuessResponse>
    {
        private readonly IConsoleService _console;

        public GuessHandler(IConsoleService console)
        {
            _console = console ?? throw new ArgumentNullException(nameof(console));
        }

        public Task<GuessResponse> Handle(GuessRequest request, CancellationToken cancellationToken)
        {
            _console.WriteLine($"Is it a {request.Guess}?");

            return Task.FromResult(new GuessResponse { Guess = request.Guess });
        }
    }
```

## Console Application
The final step is to create the console application to provide an implementation for the `IConsoleService` and call the flow.

The MediatR `AddMediatR` extension method is used to register the exchanges and handlers with the IoC container. A singleton [`ConsoleService`](https://github.com/andybalham/FlowR/blob/master/FlowR/Samples/TwentyQuestions/TwentyQuestionsConsole/ConsoleService.cs) is registered as well.

The resulting service provider is used to obtain an `IMediator` implementation, which is used to despatch the request to run the flow. 

```csharp
    static void Main(string[] args)
    {
        var serviceCollection =
            new ServiceCollection()
                .AddMediatR(typeof(TwentyQuestionsRequest).Assembly)
                .AddSingleton<IConsoleService>(new ConsoleService());

        using (var serviceProvider = serviceCollection.BuildServiceProvider())
        {
            var mediator = serviceProvider.GetService<IMediator>();

            var response =
                mediator.Send(new TwentyQuestionsRequest())
                    .GetAwaiter().GetResult();

            Console.WriteLine("****************************************************");
            Console.WriteLine($"Guess: {response.Guess}");
            Console.WriteLine($"Trace: {response.Trace}");
        }
    }
```

Once the flow is complete, the `Guess` value is outputted from the response along with the `Trace` value. The `Trace` value is a FlowR-specific property and contains a summary of the path through the flow. Running the program gives output like the following:

```
Does it have legs?
[Y]es, [N]o
y
How many legs does it have?
[2], [4]
4
Does it eat hay?
[Y]es, [N]o
n
Is it a Cat?
****************************************************
Guess: Cat
Trace: AskHasLegs -> HasLegs ? Y -> AskLegCount -> LegCount ? 4 -> AskEatsHay -> EatsHay ? N -> GuessCat
```
