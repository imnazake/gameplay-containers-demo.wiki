# How to Fix Invalid Blueprint Widget for Gameplay Container From Entity Widget

- Remove the old widget blueprint, and recreate another widget blueprint inheriting from `GameplayContainerFromTargetEntityWidget` class then press select.

![wewewe](https://github.com/user-attachments/assets/f1177958-8e79-485d-b2eb-b647dc5be8d2)

- Add a `NamedSlot` to the newly created widget blueprint and call it `Container` or whatever you like

![01](https://github.com/user-attachments/assets/0caf82fc-f21f-4050-9ce3-fa46002ef3d7)

- Now go to the widget blueprint graph side, and create 2 variables first one of type `GameplayContainerComponent` object reference and the second one of type `GameplayContainerWidget` object reference as show in the picture

- Next implemnent the function `OnContainerFromTargetEntityChanged` from the functions override under the event graph, then add the blueprint code and nodes following the picture below

![02](https://github.com/user-attachments/assets/6623aecc-c9e7-4f8a-91a8-9b7e4200fe20)

![03](https://github.com/user-attachments/assets/e6130233-e534-4883-8553-466184822051)

![wdwdwd](https://github.com/user-attachments/assets/05c5c1cf-a550-4a1e-878d-ad5c97474410)

- Now head to `W_Inventory_Window` widget in the `UI` folder and delete the old blueprint widget if its still in there, then add the new one you just created

![055](https://github.com/user-attachments/assets/054f615a-79f3-44f3-93f8-5dd696a57027)

- Next, change the settings to make in the center of the screen.

![qwdqwda](https://github.com/user-attachments/assets/7392dcdb-bfff-44c2-a3e0-882445038255)

- Now compile the blueprint and save all changes to complete the process! That's it!
