Basic Template:
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UShell;

public class CommandTemplate : MonoBehaviour, ICommand
{
    void Awake()
    {
        Shell.Main.RegisterCmd("COMMANDNAME", this);
    }
    void OnDestroy()
    {
        Shell.Main.UnregisterCmd("COMMANDNAME", this);
    }

    //Called by the help command
    public string[] GetSyntaxes(string label)
    {
        if (label == "COMMANDNAME")
            return new string[] { "SYNTAX0", "SYNTAX1", "SYNTAX2" };

        return new string[0];
    }
    //Called by the help command
    public string[] GetInfos(string label)
    {
        if (label == "COMMANDNAME")
            return new string[] { "INFORMATION0", "INFORMATION1", "INFORMATION2" };

        return new string[0];
    }
    //Called when the user press the autocompletion key (usually tab)
    public string GetCompletion(string label, string args, out List<string> options)
    {
        options = new List<string>();
        return args;
    }

    //Called by the shell
    public bool Execute(string label, string[] args)
    {
        if (label == "COMMANDNAME")
            ;//CODE TO BE EXECUTED WHEN THE COMMAND IS FIRED

        return true;
    }
}
```
Usually, we want to create multiple commands in one script:
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UShell;

public class CommandTemplate : MonoBehaviour, ICommand
{
    void Awake()
    {
        Shell.Main.RegisterCmd("COMMANDNAME0", this);
        Shell.Main.RegisterCmd("COMMANDNAME1", this);
        Shell.Main.RegisterCmd("COMMANDNAME2", this);
    }
    void OnDestroy()
    {
        Shell.Main.UnregisterCmd("COMMANDNAME0", this);
        Shell.Main.UnregisterCmd("COMMANDNAME1", this);
        Shell.Main.UnregisterCmd("COMMANDNAME2", this);
    }

    //Called by the help command
    public string[] GetSyntaxes(string label)
    {
        switch (label)
        {
            case "COMMANDNAME0":
                return new string[] { "SYNTAX0", "SYNTAX1", "SYNTAX2" };
            case "COMMANDNAME1":
                return new string[] { "SYNTAX0", "SYNTAX1", "SYNTAX2" };
            case "COMMANDNAME2":
                return new string[] { "SYNTAX0", "SYNTAX1", "SYNTAX2" };
        }
        return new string[0];
    }
    //Called by the help command
    public string[] GetInfos(string label)
    {
        switch (label)
        {
            case "COMMANDNAME0":
                return new string[] { "INFORMATION0", "INFORMATION1", "INFORMATION2" };
            case "COMMANDNAME1":
                return new string[] { "INFORMATION0", "INFORMATION1", "INFORMATION2" };
            case "COMMANDNAME2":
                return new string[] { "INFORMATION0", "INFORMATION1", "INFORMATION2" };
        }
        return new string[0];
    }
    //Called when the user press the autocompletion key (usually tab)
    public string GetCompletion(string label, string args, out List<string> options)
    {
        options = new List<string>();
        return args;
    }

    //Called by the shell
    public bool Execute(string label, string[] args)
    {
        switch (label)
        {
            case "COMMANDNAME0":
                return true;//CODE TO BE EXECUTED WHEN THE COMMAND IS FIRED
            case "COMMANDNAME1":
                return true;//CODE TO BE EXECUTED WHEN THE COMMAND IS FIRED
            case "COMMANDNAME2":
                return true;//CODE TO BE EXECUTED WHEN THE COMMAND IS FIRED
        }
        return true;
    }
}
```
If one type 'help COMMANDNAME0', this will display the following:
```
$> help COMMANDNAME0
COMMANDNAME0 SYNTAX0: INFORMATION0
COMMANDNAME0 SYNTAX1: INFORMATION1
COMMANDNAME0 SYNTAX2: INFORMATION2
```