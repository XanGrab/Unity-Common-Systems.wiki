# 🧰 Bootstrapper

A utility function used to load any persistent systems required at Runtime (e.g. `AudioManager`). Simply including this file in the project will automatically attempt to load the Prefab "Systems" Before the first scene loads. In the Editor hierarchy, a GameObject named "GlobalSystems" gets added to DontDestroyOnLoad when the runtime is initalized.

To use this script properly simply add the appropriate prefab to the [Resources](https://docs.unity3d.com/2023.3/Documentation/ScriptReference/Resources.html) folder of the project.

```
using UnityEngine;
using UnityEngine.Scripting;

[assembly: AlwaysLinkAssembly]
public class Bootstrapper {
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
    public static void Execute() {
        Object systems = Object.Instantiate(Resources.Load("Systems"));
        systems.name = "GlobalSystems";
        Object.DontDestroyOnLoad(systems);
    } 
}
```

---
Huge shout out to the developer [Tarodev](https://www.youtube.com/watch?v=zJOxWmVveXU) for introducing me to the `RuntimeInitializeOnLoadMethod` attribute