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
![aaaa](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/69aa4067-e8f6-4af1-ae61-79318dbbb8e9)

**Step 6:** After adding the C++ class for the Gameplay Ability System component (in this case, I used the `PlayerState` class), let's go ahead and edit the code. You will need to have an IDE set up on your computer to edit and compile the C++ code. Visual Studio Community edition is popular and is what most people use. I personally prefer JetBrains Rider IDE.

**Step 7:** Now that your project is open in the IDE, navigate to `Games > YourProject > Source > YourProject > YourProject.Build.cs` file.

See the image below for reference:

![qqq](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/7fb88e49-4d26-4650-939a-f5639058d607)

**Step 8:** Now open `YourProject.Build.cs` and add the following module dependencies: `"GameplayAbilities"`, `"EnhancedInput"`, `"GameplayContainers"`.

See the image below for reference:

![qqdwqdwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/76fbc71f-4ab8-41e0-85f1-21f2d12f0846)

**Step 9:** Click "Save All" in your IDE, then close the IDE and Unreal Engine Editor. Next, navigate to your project folder, right-click your Unreal project file, and choose "Generate Visual Studio project files."

See the image below for reference:

![ssqqq](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/91a5e82f-2585-4ef1-ae36-41cea81149ac)

**Step 10:** Now, open the project in your IDE again by double-clicking on the `YourProject` file (not the Unreal Engine editor file, but the one for your IDE such as Visual Studio or JetBrains Rider).

**Step 11:** Now, let's open the class we added—in this case, I added the `PlayerState`—and set up the Gameplay Ability System component.

See the code below for reference:

![0111](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/516be33f-605c-4b5d-8859-49d9d7b5e94b)

![Captureqqqqqq](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/deaf5652-9612-4ac2-a855-5cfa59e6a0df)

**Step 12:** Now, let's initialize the Gameplay Ability System. To do this, we will need to create a character class (or a pawn class if your project does not use the character class). You will need to compile the current code to open the Unreal Editor and add a Character C++ class to your project.
You can press the green triangle button to compile and start the unreal engine editor from your IDE (Or simple click save all and then open the editor from your project folder and it will automatically compile the code)

See the image below for reference:

![xxxx](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/d69e0f3a-575f-49d1-9c0f-181e35c826ef)

**Step 14:** In the Unreal Editor, navigate to `Tools`, select `Character Class`, and then click `Next`. Give it a name and press `Create Class`.

![aaaaa](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/8ef4d8e3-0a0a-4de3-ba67-630f4f2b541d)
![Captureqqqqdddd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/d946fc7c-d53b-4384-a2ea-6ddb50caf12f)

**Step 15:** Close the Unreal Engine Editor and return to your IDE. You should see the new Character class added there. In that class, you will need to add some functions needed for Gameplay Ability System initialization.

Now the Gameplay Containers plugin provides 4 default ready-to-use containers:

1. **Inventory Component:** Used to manage items and their quantities.
   
2. **Hotbar Component:** Allows quick access to items or abilities. (Recommended to put it in the Character class, can also work in player conrtoller)

3. **Equipment Component:** Manages player equipment to manage equipped items. (Recommended to put it in the Character class)

4. **Gameplay Container Component:** General use container component for any actor class and can be customized in subclasses or child classes inheriting from it.

**Note:** Initialization of Gameplay Containers requires the Gameplay Ability System to be initialized. Therefore, you will need to add the Gameplay Container components (Inventory, Hotbar, Equipment, etc..) from C++. (Unless you expose the required initialization functions to blueprint, which is beyond the scope of this guide).

**Step 16:** Now, let's add an Inventory, Hotbar, and Equipment components to our Character. In this example, we will use the Character class for all of them to keep it simple.

1. **PossessedBy:** Override this function to handle when the character is possessed by a controller.

2. **OnRep_PlayerState:** Override this function to handle when the PlayerState replicates to the client.

3. **Inventory, Hotbar, Equipment Components** 

![aaqdwdwqd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/c9b2a9c1-f97e-4d1e-a841-9e3913b6065b)

**Step 17:** Now, let's implement the functionality we added to the Character class.

![022](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/582c475d-2d8c-4304-b6e4-4afdddd95fa5)
![aaadwdwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/34beaa7c-3019-4ed0-8d5f-19a835323c16)

_**NOTE:** You will also need to add and implement this function for the equipment component to work properly_
**PostInitializeComponents** In your character class, player controller class, or player state...

![00022](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/e47c7739-0226-4ae4-90ad-35b9c3acfd5a)
![00333](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/a042730e-4371-4c51-b46e-a6da5e41ab52)

**Step 18:** Everything should now be ready on the C++ side. Let's proceed to set up and configure the editor.
Press the green triangle button again to compile the project code and run the Unreal Engine Editor.

**Step 20:** With Unreal Engine Editor open, go to the Content Browser. Press the settings button on the left and ensure that "Show Plugin Content" is checked.

![sssss](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/17db355b-a428-4f00-a317-0d52c6903c4a)
![aaa](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/eb174525-d9b7-4739-b754-5c8afff6403e)

**Step 21:** Now, let's open our Character class blueprint (if your project was a blueprint project). Reparent your Character class to inherit from the class you created in C++, `MyCharacter` in this case.

_**NOTE:** If your project was a c++ project already you might skip this_

![Captureaaaa](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/5c188a76-df75-4bd0-b702-76db93b0fd33)
![wwwww](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/3638eee8-9c4d-4614-8a09-35e814c0320c)
_Choose the class you created in C++_
![Captureadaadad](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/78ee03c2-4362-4960-87ad-39d38458b388)

**Step 22:** After reparenting the Character class, you should see that components have been added from the C++ Character class we created.

![testet55](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/05a610cb-f490-41a7-86f9-83ccca35851d)

**Step 23:** Now, let's configure the components we added to our Character class.

Starting with the inventory component make sure the container definition for each component is selected correctly.

![dqwdqwdqwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/09f12450-4cf1-4508-9573-a9f43637d791)
![Capture](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/ca4b5bdd-d981-49a2-8b70-cfe2296eb5d1)

_In the container definition data asset you can specify how many slots the container will have and the UI style and widgets used to represent the container in the user interface. You can modify those settings as you wish_

![Capturessss](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/cfcc2e03-6417-4a8c-8bf1-6320345ed02b)

**Step 24:** Make sure the container definition for every container is properly selected.

![qwdqwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/c363a405-af1a-4a25-8096-0bfa25f361c3)
![aqdqwdqwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/aca3ff0c-4360-4449-a016-5ee4d3eabec1)

_**NOTE:** Startup Items allows you to specify which items should be added to the container initially when the game starts._

![asdasdasd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/a99cad77-bd4d-46a0-86ab-ec5f11b564ec)

**Step 25:** Now, let's add the input mapping context of the Gameplay Container plugin to the player. I do this in the Begin Play function for this project, adding it after the default player mapping context.

![ddwdwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/ed08e7c7-d7b3-4b64-b866-b4c957fbbc66)
![qwdqwdqwdaaa](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/601f10f2-e740-4576-a26b-a2990710673d)


