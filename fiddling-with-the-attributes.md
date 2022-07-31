In this part i will talk about the attributes, yes both of them. 
We have the [CommandAttribute](https://github.com/MJTSgamer/PersonalAssistant/blob/master/PersonalAssistant/Attributes/CommandAttribute.cs)
and the [ConfidenceAttribute](https://github.com/MJTSgamer/PersonalAssistant/blob/master/PersonalAssistant/Attributes/ConfidenceAttribute.cs).
Both have their own use, first i  will talk about the CommandAttribute.

# CommandAttribute Explained
Okay, so the Command attribute is a by far the most handy thing i've made. you can in 1 line of code make a whole command.
```cs
    //this shows how:

    [Command("Hello")]
    public void Hello()
    {
        Paige.SpeakAsync("Hey there, How can i help you today?");
    }

    //This mean this method will be executed when the speech engine pick up the word "hello".
    //But that is not very handy because what if you also want it to react when you say "hi" and "hey".
    //Well i've though of that to, that's why you can do this:

    [Command("Hello", "hi", "hey")]
    public void Hello()
    {
        Paige.SpeakAsync("Hey there, How can i help you today?");
    }

    //How handy is that, and the beauty of it is that the command is already implemented in the speech recognizer. so you don't have to worry about 
    //anything :).
```
for more 'behind  the scenes' explenation go to: [fiddling with the attributes Extended](...)