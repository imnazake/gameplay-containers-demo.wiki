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

**Step 26:** Now, let's implement the Hotbar component input actions. By default, the Hotbar has 6 slots, so I've added 6 input actions. You can adjust the number of slots and input actions as needed.

_**NOTE:** the slot index always starts from 0 so for the first slot its 0 and last slot is (N - 1)_

![qwdqwdqwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/bc3d5bb6-22d1-4aab-b271-e7fb982ac971)

**Step 27:** Go to the input mapping context of the Gameplay Containers plugin and make sure the input buttons for all the actions are properly set.

_**NOTE:** these are the default settings._

![asdasdasd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/72f27823-7fb5-417c-a5a5-d823371299f1)

**Step 28:** Go to the Gameplay Containers plugin, navigate to `Core > Abilities` folder, and verify the abilities settings. Make sure the abilities blueprints inherit from your project's main Gameplay Ability class. If you don't have a main Gameplay Ability class for your project, you can reparent them to use the default Gameplay Ability class.

![qwdqwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/57a736ad-921f-4cb3-b904-66c37b23f706)
![sdsadwdw](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/be2e8692-56b7-4b49-837d-1b49dd310458)

**Make sure every ability have the same settings as in the pictures below:**

![01](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/d8d40785-4c0d-43ac-8aba-3ef374e4a24c)
![02](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/280971d3-bd8f-41a8-af79-e418ff8142d6)
![03](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/8007d90d-52f9-46c0-8f5e-05676b40a267)
![04](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/7180faa7-a3d3-49ec-a20e-2c3d38e82f37)
![05](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/98aa2a9c-32c0-47f1-935d-577ceac71d8f)
![06](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/e407bb77-fe17-4916-829c-594a3d89bb59)
![07](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/7e21dd3e-b271-43a5-9687-8e8ae935552d)
![08](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/24fab83d-c96f-49fc-9d71-6a24347d5edd)
![09](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/f86ac830-147e-469c-a832-1331e5231f39)
![10](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/759d74c0-ae28-4478-944d-4e9c638f004f)
![11](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/b706803f-4f54-4af5-a659-2141d6683a02)
![12](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/a8b0a5d8-4ef0-48e0-ac5b-80212f1922e4)
![13](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/3a09093a-b454-47f4-90f6-88b2e1217968)
![14](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/bd9fd9c3-53ee-41ac-ada5-7eed6afb977c)
![15](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/ad4f24cd-6c3c-4c54-80fa-b1e795b7cdb9)

**Step 29:** If you want to use Gameplay Effects to modify the container capacity using the `CapacitySet` attribute set, you need to configure which slot type should be affected by which attribute.

**NOTE: By default we only modify the inventory capacity by inventory max capacity attribute from InventoryCapactiySet attribute set. You can add your own if you wish**

Go to `Edit > Project Settings` and under the Plugins category, click on `Gameplay Container`.

![dadadad](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/c8cee834-f752-4aba-a9ba-bcbfd7df4e77)

**Step 30:** Give all abilities from the Gameplay Containers plugin to your player character to enable usage of the inventory, hotbar, equipment components, etc.

Since the gameplay ability system is on the player state in my case I will create a blueprint that inherits from the player state class I created in C++ earlier.

**NOTE: If you already have a blueprint for the player state reparent it to use the player state class you created earlier in the C++ code.**

![dsdsd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/fa8f00a2-186f-4be9-a458-bf8e47e21ceb)

**Step 32:** Create a variable of type `Gameplay Ability Class` and make it an array. This variable will hold all the abilities that should be added to our player's Ability System component on Begin Play.

Add all the ability from GameplayContainers plugin `Core/Abilities` in this array of gameplay ability classes

![asdasdasd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/f1b6c744-32bd-474f-9a7e-4c0450135278)

Then setup the blueprint code to grant the abilities to the ability system on begin play.

![wwww](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/714284fd-319d-4079-81e7-afb3b812fd6d)

Don't forget to select the blueprint classes to be used by the game mode here:

![asdasd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/0c50d50f-b050-48c2-84d1-4ee399ad587c)

**Step 33:** Now let's setup the input for the attachment menu, and the slot context menu. We will need to create a player controller class in C++ for this to implement the `IGameplayTagAssetInterface` interface. Create a player controller C++ class and open your IDE to edit the source code

![00001](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/b807cea9-e396-4821-97b9-3a1f5b767af6)
![00002](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/987dbae6-2e05-4907-958e-66cc7863ff31)

Your C++ PlayerController should look like this,
Most importantly add IGameplayTagAssetInterface, and OwnedTags variable, then implement the interface function GetOwnedGameplayTags

![qqqq](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/b1a8eb51-8314-4efb-bab9-a41093eed559)
![002](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/4a8ec7bb-2b7e-4135-9b0c-3479b05c5b98)

**NOTE: Also make sure that you add "GameplayTags" module to your project Build.cs file like the image below:**

![000](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/ca838c03-78f8-453b-a000-1f09a9e2679a)

Now you will need to close unreal engine editor, and press button in the IDE to compile the code and run the editor.

**Step 34:** Reparent your player controller blueprint to use the player controller class created in C++

![wwqqweqe](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/ae2aeed0-bacf-40a6-8a30-5bacb1ed7cb7)
![wwww](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/8e1409e4-7f66-4b5f-870a-fb4e796e8f2e)

Now make sure you select your player controller class to be used by the world settings and the game mode :

![dwdwdw](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/a6e25f5b-d567-4bef-8395-ab4a0abc0e93)

Now open your player controller blueprint, and add the following blueprint nodes:

![qqqq](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/928150b9-43cf-4522-9d57-6e7a17b24fc9)
![qqqqqss](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/6f13aec2-b11a-4465-a6a8-e1d20f373b53)
![dwdwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/50aa39e7-6b31-4c37-b1b6-8630d125cfb5)

Next create 2 boolean varialbes in your player controller blueprint:
`bWantsToOpenContextMenu` and `bWantsToOpenAttachmentsMenu`

![qqwdqwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/66c46ec1-9aff-40e8-a38e-0c79f0af5bea)

Next, add the following input actions for handling the context menu and attachment menu:

![wdwdw](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/0e3b8fe5-6909-444c-89ec-d23a067d8ad1)
![aaaaa](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/9082566d-bc35-4522-ac4e-3a4ed8ae6d3c)

Now go to GameplayContainers plugin `UI > Templates` folder and open `W_Slot` widget:

![qqqq](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/97549283-3643-4889-b770-fd7c6d14af9f)

You will see 2 comments (white boxes with text written above):

- For this one cast the owning player to your player controller blueprint, then get bWantstoOpenAttachmentMenu variable and connect it to the end node as shown in the picture below

* Right click the cast node and click convert to pure cast to remove the execution pins from it.

![aaaaaaa](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/ab363e39-98ff-4f3e-a933-573ae22b69ec)
![qwdqwdqwdqwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/ee0aa8d4-a987-430a-af95-e02b97d390cb)

- For the other one cast the owning player to your player controller blueprint, then get bWantsToOpenContextMenu variable and connect it to the end node as shown in the picture below

![qqwdqwdqwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/d7106370-520f-4f2e-9fcf-2c459d756469)

Now press compile and save for the slot widget blueprint.

**Step 35:** Now lets setup the user interface (UI)

For the user interface, you can either replicate/adjust the layout from the `W_HUD` and `W_Inventory_Window` widgets to your own widgets, or utilize both of those widgets directly. In `GameplayContainers/Content/UI`

![dwdwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/e85ca6be-f97a-4e3d-85ed-cef97e48a042)

* Assuming that you don't have any UI setup, here is a simple setup to display the inventory, equipment, hotbar and other UI elements for the gameplay containers plugin

In your PlayerController blueprint create 2 variables of type UserWidget (Object Reference)

![qwqwdqwd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/9bd8d2f8-6916-4b88-a283-b02855fde129)

On BeginPlay event, add the following blueprint nodes, to create the UI widgets for the HUD and the inventory window.

![wdw](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/521dbd4c-023f-43cf-9016-1df0b4b1703f)

Then by default the HUD widget should be added to the view port.

Now to show or hide the inventory, I use the button "I", the following blueprint code will show/hide the inventory UI every time you press "I"

![Captureqqqq](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/48cddf85-6723-4bcb-b721-ab662647a50a)
![asdasdasd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/e1d64bb3-d856-446d-953a-f89815e32687)

After adding this you are pretty much done, now you can press Play and test the gameplay containers plugin features: the inventory system, the hotbar component and the equipment manager.

![qww](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/df495d95-adea-4983-a134-d1925a66738e)
![sdasd](https://github.com/imnazake/gameplay-containers-demo/assets/74614437/55eaae56-c57e-4d10-b72f-5e0a4fc2b10c)

Check the keybindings in the inventory window to see which keybinds perform which action.