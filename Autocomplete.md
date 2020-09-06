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