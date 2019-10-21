The topics of the bot depend on its purpose.
In our example, the [Echobot](https://github.com/ESCdeGmbH/echobot) has only one topic: *echo*. 
The topic classifier decides which topic is addressed by the user input. 

If you want to include small talk into your bot, there are two ways to do this. The first option is to handle small talk topics as a kind of topics. Thus, you distinguish in your topic classifier between a special topic and a special small talk.
The other solution is to add a new classifier, which counters the topic classifier. Both options have its advantages and disadvantages. Your decision is not restricted from our framework.

During your development process you're able to decide between two kind of dialogue courses for each small talk.
Some small talks are good to start a deeper conversation (e.g. *greeting*), for others (e.g. *test*) a single response is more beneficial. Normal, functional topics (e.g. *echo*) can always be modeled, like multi step small talk dialogues. The different dialogue models are explained more detailed in [Modelling Dialogues](https://github.com/ESCdeGmbH/chatbot-framework/wiki/Modelling-Dialogues)
