Welcome to the spark.ai wiki!

## Phase 1

Objective:  Have a production deployable application. An AI bot that will recommend the promotion of the project in the innovation game to the next phase.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a2ef4e11-7fff-8ce1-4afa-0279fe24fff9"><div dir="ltr" style="margin-left:0pt;" align="left">

Model | gpt3.5-turbo |  
-- | -- | --
Adopt and align with Prompt Engineering | LangChain ? | Develop prompt possibly with LangChain - using a chain of thoughts framework. (CoT)
Fine Tuning | No |  
RLHF | No |  
Evaluation | Manual | We will document the prompt and completion for later scrutiny.  We will need to note the human response for comparison.
Iteratively Improve mechanisms. | Prompting | Tweak the prompt to drive the outcome in the desired direction, making it possible to be used in actual training sessions.Add a degree of randomness and control.
Application Intgration | PEA | (See below)

</div></b><!--EndFragment-->
</body>
</html>

## Front End
The front end can be a Web Application hosted on a local environment —no need to be hosted online. The application will obtain the Decision Parameters from meta data and the game status and provide recommendations.

The front end will be supported by PEA (Prompt Engineering Application) that will obtain the Decision Parameters from the player, refer to the Project list and the Mandatory Capabilities (PMC) (thats the meta data) and engineer the prompt for inference.

We will also add a Degree of Randomness - as a backend/admin functionality that can influence the probability of the outcome to be either more optimistic or pessimistic.  This will provide the facilitator of the game with a point of leverage to influence Spark  the AI bots.



## In-Context data for Prompt Engineering.
This context data will be the training data that will pre-train the LLM to answer the question we will ask at the end. The training will facilitate moving the LLM's attention to the specific knowledge area that we are interested in.

The first version we will produce will not have a fine-tuned model. We will “train” the model every time we use it with prompt engineering techniques. We will move into fine-tuning in the later phases.





