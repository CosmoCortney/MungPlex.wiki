A data type describes how a certain object is interpreted and what kind of value it expresses. There are two groups of data types: primitive types such as integers, floats, booleans, pointers and complex types. Primitive types are universally the same across all common platforms and have predefined operations. Complex data types such as strings, playable characters, NPCs, artificial neurons, etc. consist of member variables that can be of primitive or complex types, as well as operations and functions specific to their type. Complex types are mostly structs or classes and don't have a predefined size.

- [Primitive Types](#primitivetypes)
  - [Integers](#integers)
  - [Floating Point]()
  - [Boolean]()
  - [Pointers]()
  - [Primitive Arrays]()
    - [Floating Point Arrays]()
    - [DIP Switches]()
- [Complex Types]()
  - [Strings]()
  - [Playable Characters]()
  - [Colors]()

<a name="primitivetypes"></a>
## Primitive Types

<a name="integers"></a>
## Integers
Integers (also referred to as whole numbers or natural numbers) are variables that represent a number without a fraction. These numbers can be either signed or unsigned. Unsigned integers can hold any value between 0 and 2 raised to the power of their bit size (z) minus 1 (2<sup>z</sup> - 1). Signed integers represent values within the range of -(2<sup>z-1</sup>) to 2<sup>z-1</sup>-1. Integers come in different lengths. The table below visualizes the lengths of integers, their ranges, and their type names.

| Common Names | Bits | Bytes | Range (scientific, dec, hex) | Usage Examples |
| ---- | ---- | ---- | ---- | ---- | 
| byte, char, int8, i8 | 8 | 1 | -(2<sup>7</sup>-1) to 2<sup>7</sup>-1<br> -128 to 127<br> 0x00 - 0xFF | lap counter, health points, item count, ammo, etc |
| unsigned char, uint8, u8 | 8 | 1 | 2<sup>8</sup>-1<br> 0 to 255<br> 0x00 - 0xFF | lap counter, health points, item count, ammo, etc |
| char (Java, C#), wchar (wide char), short, halfword, int16, i16 | 16 | 2 | -(2<sup>15</sup>) to 2<sup>15</sup>-1<br> −32,768 to 32,767<br> 0x0000 - 0xFFFF | item count, ammo, money, etc |
| unsigned char (Java, C#), unsigned short, halfword, uint16, u16 | 16 | 2 | 2<sup>16</sup>-1<br> 0 to 65,535<br> 0x0000 - 0xFFFF | item count, ammo, money, etc |
| int, long, word, int32, i32 | 32 | 4 | -(2<sup>31</sup>) to 2<sup>31</sup>-1<br> −2,147,483,648 to 2,147,483,647<br> 0x00000000 - 0xFFFFFFFF | item count, etc |
| unsigned int, unsigned long, word, uint32, u32 | 32 | 4 | 2<sup>32</sup>-1<br> 0 to 4,294,967,295<br> 0x0000000000000000 - 0xFFFFFFFFFFFFFFFF | item count, etc |
| long long, doubleword, int64, i64 | 64 | 8 | -(2<sup>63</sup>) to 2<sup>63</sup>-1<br> −9,223,372,036,854,775,808 to 9,223,372,036,854,775,807<br> 0x00000000 - 0xFFFFFFFF | item count, etc |
| unsigned long long, doubleword, uint64, u64 | 64 | 8 | 2<sup>64</sup>-1<br> 0 to 18,446,744,073,709,551,615<br> 0x0000000000000000 - 0xFFFFFFFFFFFFFFFF | item count, etc |

Integers are chosen by the expected value range during the programming process.
