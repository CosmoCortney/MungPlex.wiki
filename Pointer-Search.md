A *Pointer Search* is the process of scanning more than one memory dumps for paths that always point to a specific target value which address is not static. If you have found a cheat (or value at a certain address) and realise it no longer works after some time, changing the location or reloading the game, you might have to perform such a scan. MungPlex offers a pointer Search window that uses BullyWiiPlaza's [Universal Pointer Searcher Engine](https://github.com/BullyWiiPlaza/Universal-Pointer-Searcher-Engine).<br>
Before you start, please read the [following about the pointers](https://github.com/CosmoCortney/MungPlex/wiki/Data-Types#pointers) to fully understand what they actually are.

- [Pointer Searches in Detail](#pointer_search)
- [Save Memory Dumps](#save_memory_dumps)
- [Open Memory Dumps](#open_memory_dumps)
- [Pointer Scan Settings](#pointer_scan_settings)
- [Creating a Cheat with Pointers](#pointer_cheats)

<a id="pointer_search"></a>
## Pointer Searches in Detail
In detail, a *Pointer Search* scans a memory dump for pointers that point to or near the target value. This process is then repeated with at least one more memory dump and target address. Paths that match between the all memory dumps are then returned as results.<br><br>
The below example shows a pointer path starting at 0x801B61AC in two different memory dumps. At 0x801B61AC a pointer is located to an in-game object. Adding 0x40 to the pointer will lead to the x-coordinate of the object.<br>
<img width="49%" alt="ptr1" src="https://github.com/user-attachments/assets/afe62c24-d7c9-440b-b0a3-192634479348"> 
<img width="49%" alt="ptr2" src="https://github.com/user-attachments/assets/ceed661d-7f95-4907-abfe-fc36c1ea39a6"> 

<a id="save_memory_dumps"></a>
## Save Memory Dumps
On the bottom of the Pointer Search frame you can find options for memory dumping. Simply select the target region from the drop down menu and click <kbd>Dump</kbd>. This will same the memory dump to `.../Documents/MungPlex/PointerSearch/*platform*/*game_id*/`.<br>
![image](https://github.com/user-attachments/assets/27743c7b-d420-4fdb-b301-5495e002afeb)

<a id="open_memory_dumps"></a>
## Open Memory Dumps
The <kbd>Add File</kbd> button opens a file dialog to add memory dumps to the list.<br>
![image](https://github.com/user-attachments/assets/f6487922-59dc-43ed-863e-0c9822b02bd0)

- `Starting Address`: The memory dump's logical starting address.
- `Target Address`: Where the value has been found within the memory dump.
- `Correspondence`: The corresponding Search. 0 = initial, 1 = first comparison, 2 = second comparison, ...

<a id="pointer_scan_settings"></a>
## Pointer Scan Settings
![image](https://github.com/user-attachments/assets/ac779a9f-cdb1-43b6-9037-0eab65fca9fa)



- `System Preset`: Auto-selects certain settings depending on the selected system.
- `Big Endian`: Whether the memory dumps are big endian (reversed byteorder)
- `Print Visited Addresses`: Additionally print visited addresses
- `Print Module Names`: Whether to print file/module names instead of initial address
- `Minimum Offset`: Smallest offset value to be considered. Negative values allowed. A lower value may increase results count but also the scan time
- `Maximum Offset`: Biggest offset value to be considered. A bigger value may increase results count but also increase scan time
- `Min. Pointer Depth`: Minimum pointer depth level. A value of 1 means a single pointer redirection is being considered. Values bigger than 1 mean that pointers may redirect to other pointers. This value is usually always 1
- `Max. Pointer Depth`: Maximum pointer depth level. A value of 1 means a single pointer redirection is considered. Values bigger than 1 mean that pointers may redirect to other pointers. This value can be the same as *Min. Pointer Depth* if you don't want any extra depth. A higher value will increase the results count but also scan time
- `Address Width`: Address width of the dump's system
- `Results File`: Where to save the results file
- `Max. Pointer Count`: Maximum amount of pointers to be generated. Smaller values may decrease scan time and but also the likeability to find working pointer paths
- `Input Filetype`: Whether to use Memory Dumps or Pointer Maps
- `Clear List`: Clears the dump file list
- `Scan`: Performs the pointer scan
- `Results`: Lists all results
- `Region`: Select region to be dumped
- `Dump`: Dump selected region 

<a id="pointer_cheats"></a>
## Creating a Cheat with Pointers
With MungPlex' custom Lua functions it is possible to easily implement cheats that use pointer paths. First load the initial pointer into a variable and  then add the offset to it. Then you can read from that pointer or write to it. The IsInRange() function can be used to ensure only valid pointer paths  are accessed to prevent crashing the game. 

```lua
ptr = ReadUInt32(0x801B61AC)
xPos

if IsInRange(ptr, 0x80B00000, 0x80D00000) then
    ptr = ptr + 0x40
    xPos = ReadFloat(ptr)
end
```