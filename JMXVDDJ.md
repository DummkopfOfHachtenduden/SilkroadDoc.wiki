The JMXVDDJ 1000 file describes a container for textures.

```cs
12  string  Signature           //JMXVDDJ 1000
4   int     TextureBufferSize   // in bytes
4   int     TextureType         // 3 = DDS
*   byte[]  TextureBuffer
```