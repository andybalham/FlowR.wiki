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
TODO

## Handlers
TODO

# Testing

## Overview
TODO

## Flow Tests
TODO

## Activity Test
TODO

## Discovery Test
TODO
