Given a script, you can easily create commands to interact with your code at runtime using attributes.
```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Example : MonoBehaviour
{
    bool boolean;

    char character;
    char Character
    {
        set { character = value; }
        get { return character; }
    }

    int integer { set; get; }

    Vector3 vect;
}
```
```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UShell;

public class Test : MonoBehaviour
{
    [Convar]
    bool boolean;

    char character;
    [Convar]
    char Character
    {
        set { character = value; }
        get { return character; }
    }

    [Convar]
    int integer { set; get; }

    [Convar]
    Vector3 vect;

    void Awake()
    {
        Shell.Main.RegisterInstance(this);
    }
    void OnDestroy()
    {
        Shell.Main.UnregisterInstance(this);
    }
}
```