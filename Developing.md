The following sections introduces how to develop RaiSimUnity on Linux (Ubuntu 18.04 LTS).

## Unity Hub and Unity Editor

Unity Hub is a management tool for Unity Projects and installation. See [this](https://docs.unity3d.com/Manual/GettingStartedInstallingHub.html) for more details about Unity Hub.

1. Get Unity Hub. Unity Hub 2.0.0 for Linux is available on [here](https://forum.unity.com/threads/unity-hub-v2-0-0-release.677485/)
2. Once you download Unity Hub, install appropriate version of Unity. 
    - RaiSimUnity is only tested in Unity 2019.2.9 and 2019.2.13 but develop RaiSimUnity with Unity >= 2019.2.13 would not be a big problem; please leave an [Issue](https://github.com/leggedrobotics/RaiSimUnity/issues) if there's compatibility problem.
    - If you cannot find 2019.2.9 or 2019.2.13 from Unity Hub, go to [download archive](https://unity3d.com/get-unity/download/archive).
    ![Unity Hub - Install Unity](img/unityhub1.png)
3. Add RaiSimUnity project by adding a directory contains source code. (see [this](installataion) for getting source code)
![Unity Hub - Add Project](img/unityhub2.png)
4. Open RaiSimUnity project and open ```Assets/Scenes/RaiSimUnityScene```)
![Unity Hub - Open Project](img/unityhub3.png)

Now you can develop and build RaiSimUnity project.

## Rider IDE (optional)

We strongly recommend to use [JetBrains Rider IDE](https://www.jetbrains.com/rider/) to edit and debug scripts. 

1. Open RaiSimUnity project from Unity Editor.
2. Set your default editor to Rider on Edit > Preference > External Tools > External Script Editor 
    - See [this](https://answers.unity.com/questions/1240640/how-do-i-change-the-default-script-editor.html)
3. You can now open your Unity script in Rider. Once you open C# script by double click in Unity Editor it will automatically redirect you to Rider.
![Rider](img/rider.png)
    - You can run, edit and debug your Unity project from Rider
    - See [this](https://blog.jetbrains.com/dotnet/2017/08/30/getting-started-rider-unity/) for more details.

### Debugging 

1. Run debug in Rider by pushing debug button. 
2. Start application by pushing start button in Rider.
3. You can set breakpoints in Rider. 

<!-- 2. Create C# Script in the Assets directory
3. Create 'root' GameObject by ```GameObject > Create Empty``` 
4. Add your C# script on the 'root' object.
5. Edit your C# script by open the script. (will automatically redirect to Rider)
6. Write your code, run and debug.  -->


