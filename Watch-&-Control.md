The *Watch & Control* window features a huge variety of possibilities to watch and control values in real-time.
<br><br>
<img src="https://github.com/user-attachments/assets/5b890f75-3733-4de8-a303-10369970c584" height="520">

- [List Settings](#list_settings)
- [View Settings (All Types)](#view_settings)
- [Integral View](#integral_view)
- [Float View](#float_view)
- [Bool View](#bool_view)
- [DIP Switch View](#dip_switch_view)

<a id="list_settings"></a>
## List Settings
- `New Item's Type`: Select the generic type of value watch
  - `Integral`: Integer types
  - `Floats`: Floating point types
  - `Bool`: Boolean value
  - `DIP Switch`: 32-bit DIP Switch

- `Add Item`: Adds a new item of the selected type to the list
- `Save List`: Saves list

<a id="view_settings"></a>
## View Settings (All Types)
- `Title`: Name of the entry
- `Active`: Whether the view is active or not
- `Int/Float Type`: Subsidiary type (not applicable for bools and DIP switches) 
- `Delete`: Deletes the entry
- `Write`: Writes the defined value to the game instead of reading it
- `Use Module`: Use the given module for pointer path
- `Pointer Path`: The Address/Pointer path expression where the target value is located
- `Target Addr Range`: Range the pointer path's final address must be within. Ignored if the path only consists of a single address

<a id="integral_view"></a>
## Integral View
- `Hex`: Whether to view the value as hex
- `Value (no label)`: The current value as either hex or decimal
- `Plot Range`: Minimum and Maximum values to be represented by the histogram
- `Progress Bar/Slider`: If the View is in read mode a Progress bar will be displayed. In Write more a Slider will be available for quick value adjustment

<a id="float_view"></a>
## Float View
- `Value (no label)`: Current value
- `Plot Range`: Minimum and Maximum values to be represented by the histogram
- `Progress Bar/Slider`: If the View is in read mode a Progress bar will be displayed. In Write more a Slider will be available for quick value adjustment

<a id="bool_view"></a>
## Bool View
- `Is Set`: Whether the current boolean value is set

<a id="dip_switch_view"></a>
## DIP Switch View
The top-left bit is the least significant bit of the 32-bit DIP. Each entry has a text field to describe what the flag represents

