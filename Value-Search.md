A value search is the general process of scanning the RAM for values to edit. This is the main process of memory-hacking a game! Below you can find many examples sorted by difficulty. However, not every game behaves the same and another approach might be needed.

- [Known Value Search](#known_value_search)
- [Unknown Value Search (ToDo)]()
- [Infinite Time (ToDo)]()
- [Instant Win (ToDo)]()
- [Speed Code (ToDo)]()
- [Unlock Items (ToDo)]()
- [Audio Hacks (ToDo)]()
- [Teleportation (ToDo)]()
- [Moon Jump (ToDo)]()
- [Color Modifier (ToDo)]()
- [Size Modifier (ToDo)]()
- [Level Modifier (ToDo)]()
- [Modifying Actors (ToDo)]()
- [Auto Pilot (ToDo)]()
- [Trial-and-Error Code Hacking (ToDo)]()
- [Heuristic Code Hacking (ToDo)]()
- [Widescreen Hack (ToDo)]()
- [Walk in Air (ToDo)]()
- [Walk Through Walls (ToDo)]()
- [Unlock Debug Features (ToDo)]()
- [Unlock Unused Features (ToDo)]()

<a id="known_value_search"></a>
## Known Value Search
This is probably the simplest search method and most suitable for any beginner! A *Known Value Search* is used to hack codes like *infinite cash*, *infinite ammo*, to maximize stats, ... anything of which the **exact value is known**.
<br>
In the beginning of a *Known Value Search* you search for the current value that is being displayed. It's always good practice to pause the game to prevent the value from changing before the current scan has completed. After that, unpause the game, make the value change and scan for the updated value. Repeat this until you are left with only a few possible results. You can now test them one-by-one and as soon as the value on screen changes to the value you entered, you have found the address!
<br><br>
*Side Note*:
Sometimes the some values won't update until it is updated by the gams. For instance, if you set an on-screen value from 10 to 100 through value poke it might not change at all (at least visually). If the game adds 1 to it it will jump from 10 to 101. Keep this in mind if all tested values didn't result in any change.

### Example 1: 999 Rings (Sonic Adventure 2: Battle)
<details>
<summary><kbd>Click to reveal</kbd></summary>

<ol>
<li> Estimate the value's range: The amount of rings is never negative and can theoretically go up to 999. So it is most likely an unsigned 16-bit integer. Select a <i>primitive</i> value type of <i>Int 16</i> and leave the <i>signed</i> checkbox unchecked.
<br>
<img alt="Value Select" src="https://github.com/user-attachments/assets/932c372b-9196-41d3-9d34-45903b84bba9">
</li>
Check the current amount of rings. Set the <i>Comparison Type</i> to <i>Known Value</i> and enter the amount of rings (which is 5) into the <i>Value</i> textbox.
<br>
<img alt="Check current amount of rings" src="https://github.com/user-attachments/assets/e5ccfcc2-802e-4083-99b5-88b27253e6c9"> 
<img alt="Enter current amount of rings" src="https://github.com/user-attachments/assets/754040f9-f5b4-4be9-b9eb-656a2abf5e17">
</li>
<li>
Click <kbd>Search</kbd> and let the first scan process. As you can see we are left with way too many possible results to test.
<br>
<img alt="Too many possible results" src="https://github.com/user-attachments/assets/cda09fd3-1945-4b8c-aa3f-83b7f7ed226f">
</li>
<li>
Make the value in-game change again and do another scan but with the new value (which is 8 in the given example).
<br>
<img alt="Ingame value updated" src="https://github.com/user-attachments/assets/2475dbbd-f0ed-4ae8-9286-69ebed1afedd">
<img alt="Values transferred to value search" src="https://github.com/user-attachments/assets/5288134a-215e-47bd-80c8-a6b0e37b2fbd">
</li>
<li>
Now we are left with only 7 possible results. This amount of values is low enough to start testing. 
</li>
<li>
Click the the first result so its address and value are moved to the <i>Value Poke</i> section. Change the value to something different than the currently displayed value and click <kbd>Poke</kbd>. If nothing happens, try the next one until it updates.
<br>
<img alt="Testing values" src="https://github.com/user-attachments/assets/86e2dca1-d0c1-4aa4-bcdb-411e657a5da8">
<br>
<img alt="Testing values again" src="https://github.com/user-attachments/assets/2c927420-366c-4483-ab09-3f4d0d1bc03a">
<br>
<img alt="Tested value modified in-game value" src="https://github.com/user-attachments/assets/47ff5ced-22aa-4974-9c2e-5695de9c6ef6">
</li>
</ol>
</details>



