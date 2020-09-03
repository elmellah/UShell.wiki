Template:
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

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