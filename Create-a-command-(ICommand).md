# Hello World
You can create a command by implementing the ICommand interface:
```csharp
public interface ICommand
{
    string[] GetSyntaxes(string label);
    string[] GetInfos(string label);
    string GetCompletion(string label, string args, out List<string> options);

    bool Execute(string label, string[] args);
}
```
Example:
```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UShell;

public class CommandHelloWorld : MonoBehaviour, ICommand
{
    //We need to register and unregister our command to the shell
    void Awake()
    {
        Shell.Main.RegisterCmd("helloworld", this);
    }
    void OnDestroy()
    {
        Shell.Main.UnregisterCmd("helloworld", this);
    }

    public string[] GetSyntaxes(string label)
    {
        return new string[0];
    }
    public string[] GetInfos(string label)
    {
        if (label == "helloworld")
            return new string[] { "print \"Hello World!\"" };

        return new string[0];
    }
    public string GetCompletion(string label, string args, out List<string> options)
    {
        options = new List<string>();
        return args;
    }

    public bool Execute(string label, string[] args)
    {
        if (label == "helloworld")
            Debug.Log("Hello World!");

        return true;
    }
}
```

# Description
The GetSyntaxes and GetInfos methods are used by the 'help' command to provide a description on how to use the command. Each returns an array of string that will be formated as follows by the 'help' command:
```
$> help command
command syntax[0]: infos[0]
command syntax[1]: infos[1]
command syntax[2]: infos[2]
...
```
Example:
```csharp
public string[] GetSyntaxes(string label)
{
    switch (label)
    {
        case "help":
            return new string[]
            {
                "[-e] [command]",
                "",
                "-e",
                "command"
            };
    }
    return new string[0];
}
public string[] GetInfos(string label)
{
    switch (label)
    {
        case "help":
            return new string[]
            {
                "log informations about registered commands",
                "log all registered commands",
                "synonym of ':help'",
                "log all syntaxes of a command"
            };
    }
    return new string[0];
}
```
```
$> help help
help [-e] [command]: log informations about registered commands
help : log all registered commands
help -e: synonym of ':help'
help command: log all syntaxes of a command
```
The size of the arrays do not have to be of the same.

# Auto-completion
When implementing the ICommand interface, you can define a method for the shell to autocomplete a command.
You can either use your own implementation or use the Utils.GetCompletion method.
Example:
```csharp
public string GetCompletion(string label, string args, out List<string> options)
{
    if (label == "lds")
    {
        int sceneCount = SceneManager.sceneCountInBuildSettings;
        string[] scenes = new string[sceneCount];
        for (int i = 0; i < sceneCount; i++)
            scenes[i] = Path.GetFileNameWithoutExtension(SceneUtility.GetScenePathByBuildIndex(i));

        return Utils.GetCompletion(args, out options, scenes.GetEnumerator());
    }

    options = new List<string>();
    return args;
}
```

# Execution
The Execute method is executed by the shell when one of the labels registered is found in a command line. The array 'args' contains all the "words" that follows the label in the command line. You must return true or false at the end to tell the shell if there is an error in the syntax (false) or not (true)
Example:
```csharp
public bool Execute(string label, string[] args)
{
    if (label == "quit")
    {
        if (args.Length == 0)
        {
            Application.Quit();
        }
        else if (args.Length == 1)
        {
            int exitCode = Utils.IntParse(args[0]);
            Application.Quit(exitCode);
        }
        else
            return false; //syntax is wrong
    }
            
    return true; //no syntax error
}
```
In the above example, the command 'quit' can only takes 0 or 1 argument. If there is more than 1 argument, the syntax is wrong.

It is up to you to decide when there is an error in the syntax. The shell will print a message to the user in the case the syntax is wrong as follows:
```
$> quit 42 43
shell: quit: wrong syntax
quit [exitcode]
```
## Parsing
To convert an argument from the string type to another one (_float_ for example), you can use the method of your choice. But the **Utils** class provides a simple way of doing it. You only have to call the method for your type (_Utils.FloatParse_ for example). The advantage of using those methods is that you only need one line of code and if the format is wrong, the user will be notified with the following message:
```
$> quit fortytwo
shell: quit: cannot parse 'fortytwo' to Int32
```