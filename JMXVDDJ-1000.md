```csharp
12  string  Header                              //JMXVDDJ 1000
4   uint    TextureSize
4   uint    TextureHeaderLength                 //Joymax writes 3 for "DDS" however the real DDS-Header is 4 bytes -> "DDS "
*   byte[]  TextureFileBuffer
```