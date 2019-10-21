In our framework exist three different kinds of dialogues:
1) Base dialogues
2) Multi step small talk dialogues
3) Single step small talk dialogues

**Base dialogues** are dialogues for [Topics](https://github.com/ESCdeGmbH/chatbot-framework/wiki/Topics). These dialogues enable you to choose your course dependent on the used question type. According to type you can define combination of steps you've set. The base dialogue can also be used to begin a deeper conversation (e.g. by counter questions) or to react specifically on different formulations of the input. 
To be able to stay in context of the current conversation the bot sets its state. Therefore, our framework secures to continue in the correct dialogue.

### **Small talk dialogues**
Small talk dialogues are mostly independent of a question type. For each small talk there should be different possibilities to answer. For that reason, we stored a set of responses in Json files for every small talk topic. These responses are chosen randomly by predefined steps. 

**Multi step small talk dialogues** are for that kind of small talk, which needs more than just an accepting answer. In multi step small talk dialogues steps can be combined as in base dialogues. You also could counter questions or waiting for other user responses before continuing the defined course as in base dialogues.

**Single step small talk dialogues** are no *real* dialogues. In fact, they are just responses, randomly chosen from an Json file. The advantage of the distinction between single and multi step small talks clears structure, saves code and increases the maintainability. To add a new single step small talk just add the Json file with the name of your classification intent.


