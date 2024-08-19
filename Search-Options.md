In order to search for a certain value in <abbr title="Random Access Memory">RAM</abbr> you can choose between many different search options. Some are exclusive to some data types while others are universally applicable.

- [Range Options](#range_options)
- [Value Type Options](#value_type_options)
- [Search Types](#search_types)
- [Comparison Options](#comparison_options)
- [Testing Values](#testing_values)

<a id="range_options"><a/>
## Range Options
If a system has more than one memory region you can usually select between all of them or some of the available ones.
 
![Screenshot 2024-08-19 193117](https://github.com/user-attachments/assets/c7a1e8dd-55df-4888-89a3-8755a5f91b6a)

### Range Start/End
It is possible to manually define the beginning and end of a range. This is useful to speed up the search process if you vaguely know where the desired value is located.

### Cross-Region
With this option it is possible to scan multiple memory regions at once. By redefining the range start and end you can skip certain ranges entirely if desired.

### Endianness
Before you start a search you can define whether the search should handle the target memory area as [little endian or big endian](https://github.com/CosmoCortney/MungPlex/wiki/Endianness). The best option is usually automatically selected, but in some cases you may change it manually.

### Re-reorder Region
Some emulators [reorder](https://github.com/CosmoCortney/MungPlex/wiki/Endianness#reorderedmemoryregions) the emulated Memory in 2 or 4 byte chunks of the opposite of their original endianness. This option ensures all values and addresses are still properly considered. The best option is automatically selected for you but you can always change it if required.

### Writable and Executable Regions
Memory regions may have different access permissions. Readable ranges are always considered. With the *write* and *exec.* checkboxes you can also define whether to include writable and executable regions as well. It is always considered good practice to also include writable regions.

<a id="value_type_options"><a/>
## Value Type Options
You can select between several value type categories and specifications to setup the search.

### Primitive Datatypes
You can read more about primitive datatypes [here](https://github.com/CosmoCortney/MungPlex/wiki/Data-Types#primitivetypes). As of now MungPlex features the following primitive types: int8, int16, int32, int64, float, double.
You can also select the signedness for integer types.

![Screenshot 2024-08-19 202000](https://github.com/user-attachments/assets/dda799eb-82f1-47e1-867f-4418158f8401)

### Arrays
Array types allow you to scan for sequences of values of unsigned integer types (uint8, uint16, uint32, and uint64). Elements are separated by commas (,) and each element can be of another [numeral system](https://github.com/CosmoCortney/MungPlex/wiki/Numeral-Systems). Wildcards (indexes to be ignored) can be expressed with a #.

Example (unsigned int16 array): <ruby>0x1337<rt>hex</rt></ruby>, <ruby>069<rt>oct</rt></ruby>, <ruby>420<rt>dec</rt></ruby>,<ruby> #  <rt>wildcard</rt></ruby>

### Text Types
These allow you to search for texts/strings occurring in the RAM. You can select of a big variety of character encodings. However, it is often not known which encoding a game uses.
The following encodings are available:
- `ASCII`
- `UTF-8`
- `UTF-16 LE`
- `UTF-16 BE`
- `UTF-32 LE`
- `UTF-32 BE`
- `Shift-Jis CP932`
- `KS X 1001`
- `Jis X 0201 Full Width`
- `Jis X 0201 Half Width`
- `ISO-8859-1` - `ISO-8859-16`
- `Pokémon Gen I English`
- `Pokémon Gen I French/German`
- `Pokémon Gen I Italian/Spanish`
- `Pokémon Gen I Japanese`

### Color
It is possible to search for color values appearing in textures, meshes, effects and so on.
The following color types are available:
- `RGB888`: 24-bit color value commonly used in 3D games
- `RGBA8888`: Same as above but with an additional 8-bit alpha channel
- `RGB565`: 16-bit color value commonly used in textures of GameCube/Wii games
- `RGB5A3`: 16-bit color value with alpha flag commonly used in textures of GameCube/Wii games. The alpha channel can be enable by checking the *force alpha* checkbox
- `RGBF`: Floating point/HDR variant of RGB888. Commonly used for colors that require smooth transitions like the engine flames in F-Zero GX or ink in Splatoon
- `RGBAF`: Same as RGBF but with an additional alpha channel

<a id="search_types"><a/>
## Search Types
There're two main search types to be aware of. Known value searches and unknown value searches. 

### Known Value Search
This type of search compares any value in RAM against a specific known value. All values that correlate with the comparison options will be listed in the results are.

### Unknown Search
An unknown search always begins with an initial scan of the RAM. Then you compare all values of the last scan against the current state of the RAM to filter the the results. This is used if the exact value is not known but you can tell whether it has increased, decreased or stayed the same. This is the case for energy bars, speed values, ...

### Mixed Search
You can change the Search Type off-the-cuff to if desired. This may come in handy if you lost track of the exact value but know whether it has increased, decreased or stayed the same.

<a id="comparison_options"><a/>
## Comparison Options
Comparison types define how the RAM is scanned to filter the desired value(s) from all the unwanted ones.

### Equal
This checks all values for equality. This means, in a known value search all values that are equal to the known value will be filtered from all the others. In an unknown value search all current values that are equal to the previous scan's values will be filtered from all the others.
This comparison type may also be referred to as *unchanged*.

### Unequal
This checks all values for inequality. This means, in a known value search all values that are not equal to the known value will be filtered from all the others. In an unknown value search all current values that are not equal to the previous scan's values will be filtered from all the others.
This comparison type may also be referred to as *changed* or *not equal*.

### Greater Than
This means, in a known value search all values that are greater than the known value will be filtered from all the others. In an unknown value search all current values that are greater than the previous scan's values will be filtered from all the others.
This comparison type may also be referred to as *bigger than*.

### Greater Than or Equal
This means, in a known value search all values that are greater than or equal to the known value will be filtered from all the others. In an unknown value search all current values that are greater than or equal to the previous scan's values will be filtered from all the others.
This comparison type may also be referred to as *bigger than or equal*.

### Less Than
This means, in a known value search all values that are less than the known value will be filtered from all the others. In an unknown value search all current values that are less than the previous scan's values will be filtered from all the others.
This comparison type may also be referred to as *smaller than* or *lower than*.

### Less Than or Equal
This means, in a known value search all values that are less than or equal to the known value will be filtered from all the others. In an unknown value search all current values that are less than or equal to the previous scan's values will be filtered from all the others.
This comparison type may also be referred to as *smaller than or equal* or *lower than or equal*.

### AND
This means, in a known value search all true bits of the known value must be also true in the scanned values. In an unknown value search all current values are checked if their true bits are also set within the previous scan's values.

### OR
This means, in a known value search at least one true bit of the known value must be also true in the scanned values. In an unknown value search all current values are checked if at least one of their true bits is also set within the previous scan's values.

### Increased By
This scans for all values being increased by a certain amount amount since the previous scan.

### Decreased By
This scans for all values being decreased by a certain amount amount since the previous scan.

### Value Between
This scans for all values within a certain range. 

### Value Not Between
This scans for all values outside a certain range.

<a id="testing_values"><a/>
## Testing Results
A list of all results will be shown after every scan. MungPlex features certain options for testing.

### Poke
The *Poke* button writes the value defined in the text box to the given address only once.

![Screenshot 2024-08-19 193542](https://github.com/user-attachments/assets/a05ff1a8-7f5b-42f7-a7da-0eff7be4f24e)

### Previous Value
Sometimes you might want to poke the previous value instead of the current one. By checking this option the value inside the textbox will be ignore and the previous one(s) will be used instead.

### Multi-Poke
If this checkbox is checked, it is possible to select multiple values to test at once. To select a certain range click the first desired item to select it, then hold <kbd>SHIFT</kbd> and click the last one you need. If you want to cherry pick only a few value you can do so by holding <kbd>CTRL</kbd> (or <kbd>STRG</kbd>) and clicking all desired values. 

![Screenshot 2024-08-19 194035](https://github.com/user-attachments/assets/a8d7cba3-9849-4c9f-b708-b2440364e0d5)
