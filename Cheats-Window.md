This frame allows you to execute cheats of your search results as lua scripts. If you are unfamiliar with the lua programming language you can check out the [official lua reference manual](https://www.lua.org/manual/5.4/). Not deep understand of Lua is required to create simple cheats.

- [MungPlex Custom Lua Functions and Variables](#mungplex_lua)
  - [Read Functions](#read_functions)
  - [Write Functions](#write_functions)
  - [RAM Fill and Slide](#ram_fill_and_slide)
  - [Log Functions](#log_functions)
  - [Misc. Functions](#misc_functions)
  - [Registers](#registers)
  - [Get Module Addresses](#get_module_addresses)
- [Cheat List](#cheat_list)
- [Cheat Information](#cheat_information)
- [Old-School Cheat to Lua Cheat Conversion](#cheat_convert)
- [Cheat Control](#cheat_control)

<a id="mungplex_lua"></a>
### MungPlex Custom Lua Functions and Variables
In order to interact with games it is necessary to have custom functionalities.
In the following you will learn about all additional features required to create cheat codes written in Lua with extensions for MungPlex.

<a id="read_functions"></a>
### Read Functions
The following functions can be used to read data from memory:
<details>
<summary><kbd>Show</kbd></summary>
<ul>
    <li><code>bool ReadBool(uint64 address)</code>: returns the boolean value located at <code>address</code> of the game's memory</li>
    <li><code>int8 ReadInt8(uint64 address)</code>: returns the signed 8-bit value located at <code>address</code> of the game's memory</li>
    <li><code>int16 ReadInt16(uint64 address)</code>: returns the signed 16-bit value located at <code>address</code> of the game's memory</li>
    <li><code>int32 ReadInt32(uint64 address)</code>: returns the signed 32-bit value located at <code>address</code> of the game's memory</li>
    <li><code>int64 ReadInt64(uint64 address)</code>: returns the signed 64-bit value located at <code>address</code> of the game's memory</li>
    <li><code>uint8 ReadUInt8(uint64 address)</code>: returns the unsigned 8-bit value located at <code>address</code> of the game's memory</li>
    <li><code>uint16 ReadUInt16(uint64 address)</code>: returns the unsigned 16-bit value located at <code>address</code> of the game's memory</li>
    <li><code>uint32 ReadUInt32(uint64 address)</code>: returns the unsigned 32-bit value located at <code>address</code> of the game's memory</li>
    <li><code>uint64 ReadUInt64(uint64 address)</code>: returns the unsigned 64-bit value located at <code>address</code> of the game's memory</li>
    <li><code>float ReadFloat(uint64 address)</code>: returns the float value located at <code>address</code> of the game's memory</li>
    <li><code>double ReadDouble(uint64 address)</code>: returns the double value located at <code>address</code> of the game's memory</li>
    <li><code>table ReadArrayInt8(uint64 address, uint32 count)</code>: returns the signed 8-bit array of <code>count</code> elements located at <code>address</code> of the game's memory</li>
    <li><code>table ReadArrayUInt8(uint64 address, uint32 count)</code>: returns the unsigned 8-bit array of <code>count</code> elements located at <code>address</code> of the game's memory</li>
    <li><code>table ReadArrayInt16(uint64 address, uint32 count)</code>: returns the signed 16-bit array of <code>count</code> elements located at <code>address</code> of the game's memory</li>
    <li><code>table ReadArrayUInt16(uint64 address, uint32 count)</code>: returns the unsigned 16-bit array of <code>count</code> elements located at <code>address</code> of the game's memory</li>
    <li><code>table ReadArrayInt32(uint64 address, uint32 count)</code>: returns the signed 32-bit array of <code>count</code> elements located at <code>address</code> of the game's memory</li>
    <li><code>table ReadArrayUInt32(uint64 address, uint32 count)</code>: returns the unsigned 32-bit array of <code>count</code> elements located at <code>address</code> of the game's memory</li>
    <li><code>table ReadArrayInt64(uint64 address, uint32 count)</code>: returns the signed 64-bit array of <code>count</code> elements located at <code>address</code> of the game's memory</li>
    <li><code>table ReadArrayUInt64(uint64 address, uint32 count)</code>: returns the unsigned 64-bit array of <code>count</code> elements located at <code>address</code> of the game's memory</li>
    <li><code>table ReadArrayFloat(uint64 address, uint32 count)</code>: returns the float array of <<code>count</code> elements located at <code>address</code> of the game's memory</li>
    <li><code>table ReadArrayDouble(uint64 address, uint32 count)</code>: returns the double array of <code>count</code> elements located at <code>address</code> of the game's memory</li>
</ul>

</details>

<a id="write_functions"></a>
### Write Functions
The following functions can be used to write data to game memory:
<details>
<summary><kbd>Show</kbd></summary>
<ul>
    <li><code>WriteBool(uint64 address, bool value)</code>: writes the boolean <code>value</code> to <code>address</code> of the game's memory</li>
    <li><code>WriteInt8(uint64 address, int8 value)</code>: writes the int8 <code>value</code> to <code>address</code> of the game's memory</li>
    <li><code>WriteInt16(uint64 address, int16 value)</code>: writes the int16 <code>value</code> to <code>address</code> of the game's memory</li>
    <li><code>WriteInt32(uint64 address, int32 value)</code>: writes the int32 <code>value</code> to <code>address</code> of the game's memory</li>
    <li><code>WriteInt64(uint64 address, int64 value)</code>: writes the int64 <code>value</code> to <code>address</code> of the game's memory</li>
    <li><code>WriteFloat(uint64 address, float value)</code>: writes the float <code>value</code> to <code>address</code> of the game's memory</li>
    <li><code>WriteDouble(uint64 address, double value)</code>: writes the double <code>value</code> to <code>address</code> of the game's memory</li>
    <li><code>WriteArrayInt8(uint64 address, table array)</code>: writes the int8 <code>array</code> to <code>address</code> of the game's memory</li>
    <li><code>WriteArrayInt16(uint64 address, table array)</code>: writes the int16 <code>array</code> to <code>address</code> of the game's memory</li>
    <li><code>WriteArrayInt32(uint64 address, table array)</code>: writes the int32 <code>array</code> to <code>address</code> of the game's memory</li>
    <li><code>WriteArrayInt64(uint64 address, table array)</code>: writes the int64 <code>array</code> to <code>address</code> of the game's memory</li>
    <li><code>WriteArrayFloat(uint64 address, table array)</code>: writes the float <code>array</code> to <code>address</code> of the game's memory</li>
    <li><code>WriteArrayDouble(uint64 address, table array)</code>: writes the double <code>array</code> to <code>address</code> of the game's memory</li>
</ul>

</details>

<a id="ram_fill_and_slide"></a>
### RAM Fill and Slide
These functions consecutively write values and increment/decrement those alongside the address as many times as defined by `count`. Note that an address increment does not consider the value size. For instance, to consecutively write int32 values the minimum desired address increment would be 4 or -4. Increment values are signed(!). The first write does not apply any increment. If you don't want a value increment just pass a valueIncrement of 0.
<details>
<summary><kbd>Show</kbd></summary>
<ul>
    <li><code>FillAndSlideInt8(uint64 address, int64 addressIncrement, int8 value, int8 valueIncrement, uint8 count)</code>: consecutively writes <code>value</code> + <code>valueIncrement</code> to <code>address</code> + <code>addressIncrement</code> <code>count</code> times</li>
    <li><code>FillAndSlideInt16(uint64 address, int64 addressIncrement, int16 value, int16 valueIncrement, uint16 count)</code>: consecutively writes <code>value</code> + <code>valueIncrement</code> to <code>address</code> + <code>addressIncrement</code> <code>count</code> times</li>
    <li><code>FillAndSlideInt32(uint64 address, int64 addressIncrement, int32 value, int32 valueIncrement, uint32 count)</code>: consecutively writes <code>value</code> + <code>valueIncrement</code> to <code>address</code> + <code>addressIncrement</code> <code>count</code> times</li>
    <li><code>FillAndSlideInt64(uint64 address, int64 addressIncrement, int64 value, int64 valueIncrement, uint32 count)</code>: consecutively writes <code>value</code> + <code>valueIncrement</code> to <code>address</code> + <code>addressIncrement</code> <code>count</code> times</li>
    <li><code>FillAndSlideFloat(uint64 address, int64 addressIncrement, float value, float valueIncrement, uint32 count)</code>: consecutively writes <code>value</code> + <code>valueIncrement</code> to <code>address</code> + <code>addressIncrement</code> <code>count</code> times</li>
    <li><code>FillAndSlideDouble(uint64 address, int64 addressIncrement, double value, double valueIncrement, uint32 count)</code>: consecutively writes <code>value</code> + <code>valueIncrement</code> to <code>address</code> + <code>addressIncrement</code> <code>count</code> times</li>
</ul>


</details>

<a id="log_functions"></a>
### Log Functions
<details>
<summary><kbd>Show</kbd></summary>
<ul>
    <li><code>LogText(char* text)</code>: Logs the given <code>text</code> to the log frame</li>
    <li><code>LogUInt8(uint8 value, bool hex)</code>: Logs the given uint8 <code>value</code> to the log frame. If <code>hex</code> is <em>true</em>, the printed value will be in hex</li>
    <li><code>LogUInt16(uint16 value, bool hex)</code>: Logs the given uint16 <code>value</code> to the log frame. If <code>hex</code> is <em>true</em>, the printed value will be in hex</li>
    <li><code>LogUInt32(uint32 value, bool hex)</code>: Logs the given uint32 <code>value</code> to the log frame. If <code>hex</code> is <em>true</em>, the printed value will be in hex</li>
    <li><code>LogUInt64(uint64 value, bool hex)</code>: Logs the given uint64 <code>value</code> to the log frame. If <code>hex</code> is <em>true</em>, the printed value will be in hex</li>
    <li><code>LogInt8(int8 value, bool hex)</code>: Logs the given int8 <code>value</code> to the log frame. If <code>hex</code> is <em>true</em>, the printed value will be in hex</li>
    <li><code>LogInt16(int16 value, bool hex)</code>: Logs the given int16 <code>value</code> to the log frame. If <code>hex</code> is <em>true</em>, the printed value will be in hex</li>
    <li><code>LogInt32(int32 value, bool hex)</code>: Logs the given int32 <code>value</code> to the log frame. If <code>hex</code> is <em>true</em>, the printed value will be in hex</li>
    <li><code>LogInt64(int64 value, bool hex)</code>: Logs the given int64 <code>value</code> to the log frame. If <code>hex</code> is <em>true</em>, the printed value will be in hex</li>
    <li><code>LogFloat(float value)</code>: Logs the given float <code>value</code> to the log frame</li>
    <li><code>LogDouble(double value)</code>: Logs the given double <code>value</code> to the log frame</li>
    <li><code>LogBool(bool value)</code>: Logs the given bool <code>value</code> to the log frame</li>
</ul>


</details>

<a id="misc_functions"></a>
### Misc. Functions
<details>
<summary><kbd>Show</kbd></summary>
<ul>
<li><code>bool IsInRange(uint64 value, uint64 start, uint64 end)</code>: Checks if <code>value</code> is >= <code>start</code> and < <code>end</code>. This can be used to verify pointers are within a valid range to prevent possible game crashes during loading times</li>
<!--li><code>uint64 `GetModuleAddress(char* moduleName)</code>: returns the address of a process' module (e.g. GetModuleAddress("mono.dll")) </li-->
<li><code>copyMemory(uint64 source, uint64 destination, uint32 count)</code>: copies the <code>count</code> bytes of memory located at <code>source</code> to <code>destination</code></li>
</ul>
</details>

<a id="registers"></a>
### Registers
<details>
<summary><kbd>Show</kbd></summary>
These variables can be used to store and keep values across execution cycles and different cheats.
<ul>
<li><code>INTREG00 - INTREG31</code>: Integer registers</li>
<li><code>NUMREG00 - NUMREG31</code>: Float registers</li>
<li><code>BOOLREG00 - BOOLREG31</code>: Boolean registers</li>
<ul>
</details>

<a id="get_module_addresses"></a>
### Get Module Addresses
Module addresses can be returned by calling the `Modules` field and the target module name in brackets.<br>
Example: <code>Addr = Modules["mono.dll"]</code>

<a id="cheat_list"></a>
## Cheat List
A list of all saved cheats. Check each one you want to be active.
<br>
<img height="64" alt="MungPlex_cheats_01" src="https://github.com/user-attachments/assets/03d86fd2-c391-4569-a27c-a38be1a964ab">

<a id="cheat_information"></a>
## Cheat Information
This can be used to edit an existing cheat or add a new one.
<br>
<img height="666" alt="MungPlex_cheats_02" src="https://github.com/user-attachments/assets/cfeb484a-d474-45f6-8ff9-2edbe23a9a32">

- `Title`: The Cheat's title
- `Hacker(s)`: Who has made the cheat
- `Lua Cheat`: The Lua Cheat script
- `Description`: Description and usage information about the cheat
- `Add To List`: Adds new cheat to list
- `Update Entry`: Updates the currently selected entry
- `Delete Entry`: Deletes the selected cheat from the list

<a id="cheat_convert"></a>
## Old-School Cheat to Lua Cheat Conversion
This allows you to convert decrypted cheat codes to Lua. Note that some codes may not work because addresses may be shifted on emulators.
<br>
<img width="666" alt="MungPlex_cheats_04" src="https://github.com/user-attachments/assets/34f53cfa-9546-4394-9980-2278b4dd0113">

- `Cheat Format`: Select the input cheat format
- `Cheat to be converted`: The decrypted cheat code you wish to be converted
- `Convert to Lua`: A button that does what it says

<a id="cheat_control"></a>
## Cheat Control
Gives you further control of the cheat(s).
<br>
<img height="86" alt="MungPlex_cheats_03" src="https://github.com/user-attachments/assets/e987525e-e9ef-4563-8ff5-ffaedca81bc0">

- `Cheat List/Text Cheat`: Whether to execute all selected cheats or the cheat in the right text field (*Lua Cheat*)
- `Interval`: How many times a secon the cheat(s) should be executed. If the game visibly overwrites your values you may move the slider to the right.
- `Apply/Terminate Cheats`: Turns cheats on or off. If some syntactical error appears you will be notified bt the log window.