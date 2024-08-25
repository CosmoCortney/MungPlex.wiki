A value search is the general process of scanning the RAM for values to edit. This is the main process of memory-hacking a game! Below you can find many examples sorted by difficulty. However, not every game behaves the same and another approach might be needed.

- [Known Value Search](#known_value_search)
<!-- - [Unknown Value Search]()
- [Infinite Time]()
- [Instant Win]()
- [Speed Code]()
- [Unlock Items]()
- [Audio Hacks]()
- [Teleportation]()
- [Moon Jump]()
- [Color Modifier]()
- [Size Modifier]()
- [Level Modifier]()
- [Modifying Actors]()
- [Auto Pilot]()
- [Trial-and-Error Code Hacking]()
- [Heuristic Code Hacking]()
- [Widescreen Hack]()
- [Walk in Air]()
- [Walking Through Walls]()
- [Unlock Debug Features]()
- [Unlock Unused Features]() -->

<a id="known_value_search"></a>
## Known Value Search
This is probably the simplest search method and good for any beginner! A *known value* search is used to hack codes like *infinite cash*, *infinite ammo*, to maximize stats, ... anything which **exact** value is known. In the beginning of a *Known Value Search* you search for the current value that is being displayed. It's always good practice to pause the game to prevent the value from changing before the current scan has completed. After that, unpause the game, make the value change and scan for the updated value. Repeat this until you are left with only a few possible results. You can now test one-by-one and as soon as the value on screen changes to the value you have entered, you have found the address!
Sometimes the value won't update until it updates by the game's logic. Keep this in mind if tested all result didn't result in any change on-screen.

### Example 1: 999 Rings (Sonic Adventure 2: Battle)
1. Estimate the value's range: The rings value is never negative and can theoretically go up to 999. So it is most likely an unsigned 16-bit integer. Select a *primitive* value type of *Int 16* and leave the *signed* checkbox unchecked.
![image](https://github.com/user-attachments/assets/93f95760-2dc7-417a-a518-9d4df722bfc1)

2. Check the current amount of rings. Set the *Comparison Type* to *Known Value* and enter the amount of rings (which is 5) into the *Value* textbox.

![GSNE8P_2024-08-22_09-50-10](https://github.com/user-attachments/assets/b08fe493-7583-48c2-98c6-ef8353a6932c)
![image](https://github.com/user-attachments/assets/54624270-91b9-4dde-a693-15fc6c56c306)


3. Click *Search* and let the first scan process. As you can see we are left with way too many possible results to test. 

![image](https://github.com/user-attachments/assets/78335223-c9d3-404c-a271-8a7b2c641ed5)

4. Make the value in-game change again and do another scan but with the new value (which is 8 in the given example).

![GSNE8P_2024-08-22_09-53-20](https://github.com/user-attachments/assets/b64c8f32-eb42-4c3a-b587-e179560b4d94)
![image](https://github.com/user-attachments/assets/9f01cc12-4615-4ee4-aa6b-4da3ca96b625)


5. Now we are left with only 7 possible results. This amount of values is low enough to start testing. 

6. Click the the first result so its address and value are moved to the *Value Poke* section. Change the value to something different than the currently displayed value and click poke. If nothing happens, try the next one until it updates.
![Screenshot 2024-08-22 095433](https://github.com/user-attachments/assets/c03df3df-3b72-4db5-9657-9792e2d26281)

![Screenshot 2024-08-22 095516](https://github.com/user-attachments/assets/40659fb3-4111-4376-8324-fe91cf45982f)

![GSNE8P_2024-08-22_09-55-05](https://github.com/user-attachments/assets/96602fc8-801d-4fb6-9dcb-147daf12c31c)




