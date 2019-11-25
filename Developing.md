# Developing

The following sections introduces how to develop RaiSimUnity from source on Linux (Ubuntu 18.04 LTS).

## Unity Hub and Unity Editor

Unity Hub is a management tool for Unity Projects and installation. See [this](https://docs.unity3d.com/Manual/GettingStartedInstallingHub.html) for more details about Unity Hub.

1. Get Unity Hub. Unity Hub 2.0.0 for Linux is available on [here](https://forum.unity.com/threads/unity-hub-v2-0-0-release.677485/)
2. Once you download Unity Hub, download appropriate version of Unity. RaiSimUnity currently uses Unity 2019.2.13.
    - If you cannot find 2019.2.13 from Unity Hub, go to [download archive](https://unity3d.com/get-unity/download/archive) and get 2019.2.9. 
3. Add RaiSimUnity project 

## Rider IDE (optional)

We strongly recommend to use [JetBrains Rider IDE](https://www.jetbrains.com/rider/) to edit and debug scripts. 

1. Create an Unity Project on Unity Editor
    - you can set your default editor on Edit > Preference > External Tools > External Script Editor
    - see [this](https://answers.unity.com/questions/1240640/how-do-i-change-the-default-script-editor.html)
2. Create C# Script in the Assets directory
3. Create 'root' GameObject by ```GameObject > Create Empty``` 
4. Add your C# script on the 'root' object.
5. Edit your C# script by open the script. (will automatically redirect to Rider)
6. Write your code, run and debug. 

### Debugging

1. run debug on Rider by pushing debug button. 
2. start application by pushing start button on Rider.

