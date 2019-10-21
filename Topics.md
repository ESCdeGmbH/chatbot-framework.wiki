The topics of the bot depend on its purpose.
In our example, the Echobot has the topics *Greeting*, *ping* and *test*. 
The topic classifier decides which of those topics is addressed by the user input. 

During your development process you're able to decide between two kind of dialogue courses for each topic.
Some topics are good to start a deeper conversation (e.g. Greeting), for others (e.g. ping/ test) a single response is more beneficial. These different dialogue models are explained in [Modelling Dialogues]()

If you want to include small talk into your bot, there are two ways to do this. The first option is to handle small talk topics as a kind of topics. Thus, you distinguish in your topic classifier between a special topic and a special small talk.
The other solution is to add a new classifier, which counters the topic classifier. Both options have its advantages and disadvantages. Your decision is not restricted from our framework.