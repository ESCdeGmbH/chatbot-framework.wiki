This chatbot framework offers the possibility to connect your chosen classifiers.

To connect your classifier you must implement the [IClassifier interface](https://github.com/ESCdeGmbH/chatbot-framework/blob/master/Classifier/IClassifier.cs).
To ease the start with our framework we already implemented classifier connectors for [Luis](https://luis.ai) and [Rasa](https://rasa.com).

#### How to add a new classifier?
Implement the ```Task Recognize(ITurnContext context, CancellationToken cancellationToken)``` and the ```ClassifierResult GetResult(bool cleanup = true)``` methods of the [interface](https://github.com/ESCdeGmbH/chatbot-framework/blob/master/Classifier/IClassifier.cs). 

In ```Recognize``` the classifier gets the current user input and interprets it. With ```GetResults``` the classifier results can be retrieved.