## Downloading and Locating the Gameplay Containers Plugin

**Step 1:** 
Download the Gameplay Containers plugin from the Epic Games Launcher for whatever engine version you wish to use from 5.1 and above.

**Step 2:** 
After downloading, you can find the plugin in the following directory:

`{EngineDirectory}/Plugins/Marketplace/GameplayContainers`

See the image below for reference:

![01](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/726acb1a-c65a-438b-9baa-c7ba21a60868)

**Step 3:** Make sure your project is closed (the editor is not running), then copy the `GameplayContainers` plugin folder to your project and paste it inside the `Plugins` folder.

* **Note:** Create the `Plugins` folder if it does not exist already, and paste the `GameplayContainers` folder in there.

See the image below for reference:

![01](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/c01d554b-bfad-4552-99a5-0ca09385cbcf)
![03](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/c167896a-0397-4234-aaeb-1dc1ac3fb5d8)

**Step 4:** Open your project in Unreal Editor, and go to `Edit > Plugins > Gameplay` category. Ensure that the plugin "Gameplay Containers" is enabled. If it's not, click on the enable checkbox to the left, and you might be prompted to restart the editor.

See the image below for reference:

![Capturexxx](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/b9dfd6ee-0ec3-41db-b286-55084ccc4976)

**Note:** Also, make sure the `Gameplay Abilities` plugin and `Enhanced Input` plugins are enabled in your project.

**Step 5:** Now let's get to the implementation. If your project is a Blueprint project (does not have C++ code), you will need to do this step to make it a C++ project.

Go to `Tools > New C++ Class` and choose `Character`, `PlayerController`, `PlayerState`, or whatever class you would like to use for the Gameplay Ability System component, which is required to use the Gameplay Containers plugin.

**Note:** For multiplayer games, it's recommended to put the Gameplay Ability System component in the `PlayerState` or the `Character` (I prefer `PlayerState`). For single-player games, it probably does not matter; you can even put it in the `PlayerController` class.
I'm going to use the player state in this case.

See the image below for reference:

![sss](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/aafafbf3-5a04-445a-8783-5ded7ba0b83f)
![sss](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/57a90a6b-4645-49a8-898e-718613738947)
![aaaa](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/69aa4067-e8f6-4af1-ae61-79318dbbb8e9)

**Step 6:** After adding the C++ class for the Gameplay Ability System component (in this case, I used the `PlayerState` class), let's go ahead and edit the code. You will need to have an IDE set up on your computer to edit and compile the C++ code. Visual Studio Community edition is popular and is what most people use. I personally prefer JetBrains Rider IDE.

**Step 7:** Now that your project is open in the IDE, navigate to `Games > YourProject > Source > YourProject > YourProject.Build.cs` file.

See the image below for reference:

![aaaa](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/5dcedb89-ca2a-4b23-8d81-9c4295cd8444)

**Step 8:** Now open `YourProject.Build.cs` and add the following module dependencies: `"GameplayAbilities"`, `"EnhancedInput"`, `"GameplayContainers"`.

See the image below for reference:

![qqdwqdwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/76fbc71f-4ab8-41e0-85f1-21f2d12f0846)
