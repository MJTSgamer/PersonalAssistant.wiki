# THIS GUIDE IS SOMEWHAT UP TO DATE, I ADDED A NEW FEATURE BUT THE GENERAL WORKING IS THE SAME*

In this part i will go deeper into the working of the command system and attributes, so lets start!

The way the commands a registerd is trough the help of the attributecommand. when you call the Initialize() method inside the [Command System](https://github.com/MJTSgamer/PersonalAssistant/blob/master/PersonalAssistant/Services/CommandSystem.cs) class it will iterate over every method that has the commandattribute on it. that's why EVERY method that has a command attribute on it has to be public, otherwise it will not be found. <br>**Be aware for now the commands can only be made inside ExampleCommand.cs, i will have to do some rewriting to fix that.**

With that out of the way let's dive into the code:


```cs
 //these are the variables needed for the command system
 1      MethodInfo[] methods;
 2      private ExampleCommands CommandClass;
 3      public string[] AvailableCommands = Array.Empty<string>();
 4      ConfidenceAttribute fallbackConfidenceAttribute;
```

```cs
 0      public void Initialize()
 1      {

 //here is a new instance created of the class with all the commands
 2          CommandClass = new ExampleCommands();
 3          
 // all the methods with the specific CommandAttribute are gathered*
 4          methods = CommandClass.GetType().Assembly.GetTypes()
 5              .SelectMany(t => t.GetMethods())
 6              .Where(m => m.GetCustomAttributes(typeof(CommandAttribute), false).Length > 0)
 7              .ToArray();

 //we loop over every method inside the methods array to find all the commands tied to it, and write it to an string array**
 8         foreach (MethodInfo method in methods)
 9         {
10             CommandAttribute attr = (CommandAttribute)method.GetCustomAttributes(typeof(CommandAttribute), false).FirstOrDefault();
11              
12             for (int i = 0; i < attr.Commands.Length; i++)
13             {
14                 AvailableCommands = AvailableCommands.Append(attr.Commands[i]).ToArray();
15             }
16         }

 //we instantiate the fallback Confidence Attribute for when a command doesn't have a confidence attribute
17         fallbackConfidenceAttribute = new ConfidenceAttribute();
18         fallbackConfidenceAttribute.Confidence = 0.75;
19     }
```

*not the Confidence attribute, because it is useless when it doesn't have a command tied to it.<br>
**this is necesairy for the speech engine to know whaat to listen for, so this haas to be done BEFORE the speech engine is instansiated


But then how do we invoke a command?

That is increadably simple!
what you do is invoke the [InvokeCommand(string, double)](https://github.com/MJTSgamer/PersonalAssistant/blob/master/PersonalAssistant/Services/CommandSystem.cs#L49) method with the given parameters. which are the command that the speech engine recognized, and the confidence level that the  speech engine has in it. 

Lets go trough the code shall we.

```cs
 1     public void InvokeCommand(string CommandName, double Confidence)
 2     {
 //we loop over every method inside the methods array
 3         foreach (MethodInfo method in methods)
 4         {
 //then we get the commandAttribute from it
 5             CommandAttribute commandAttribute = (CommandAttribute) method.GetCustomAttributes(typeof(CommandAttribute), false).FirstOrDefault();
 6             ConfidenceAttribute confidenceAttribute = (ConfidenceAttribute) method.GetCustomAttributes(typeof(ConfidenceAttribute), 
 7             false).FirstOrDefault();
 8
 //we loop over all the commands that are in the commandAttribute           
 9             for (int i = 0; i < commandAttribute.Commands.Length; i++)
10             {
 //we check if  the command matches and if the confidence level is higher or eqeul to the hard level of confidence inside the confidenceAttrribute*
11                 if (commandAttribute.Commands[i].ToLower() == CommandName.ToLower() && confidenceAttribute.Confidence <= Confidence)
12                 {
 //and if all the check pass, we invoke that method and return.
13                     method.Invoke(CommandClass, null);
14                     return;
15                 }
16             }
17         }
18     }
```
*Or the fallbackConfidenceAttribute