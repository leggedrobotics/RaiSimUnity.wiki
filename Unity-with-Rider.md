Here we introduce how your workflow can be integrated with [JetBrains Rider IDE](https://www.jetbrains.com/rider/).

## Prerequisites 

- JetBrains Rider (or Visual Studio or VS code; whatever IDE you prefer) 
- Unity Hub and Unity Editor (linux version is available on [here](https://forum.unity.com/threads/unity-hub-v-1-6-0-is-now-available.640792/))

## Steps

1. Create an Unity Project on Unity Editor
    - you can set your default editor on Edit > Preference > External Tools > External Script Editor
    - see [this](https://answers.unity.com/questions/1240640/how-do-i-change-the-default-script-editor.html)
2. Create C# Script in the Assets directory
3. Create 'root' GameObject by ```GameObject > Create Empty``` 
4. Add your C# script on the 'root' object.
5. Edit your C# script by open the script. (will automatically redirect to Rider)
6. Write your code, run and debug. 

#### Debug 

1. run debug on Rider by pushing debug button. 
2. start application by pushing start button on Rider.