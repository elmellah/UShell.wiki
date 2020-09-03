```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CommandExample : MonoBehaviour, ICommand
{
    void Awake()
    {
        Shell.Main.RegisterCmd("hello", this);
    }

    public string[] GetSyntaxes(string label)
    {
        return new string[0];
    }
    public string[] GetInfos(string label)
    {
        return new string[0];
    }
    public string GetCompletion(string label, string args, out List<string> options)
    {
        options = new List<string>();
        return args;
    }

    public bool Execute(string label, string[] args)
    {
        if (label == "hello")
            Debug.Log("hello world!");

        return true;
    }
}
```