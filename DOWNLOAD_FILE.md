## Request
`CLIENT_DOWNLOAD_FILE_REQUEST = 0x6004`
```csharp
4   uint    ID
4   uint    unk2 //Drew: "Might be the high word of the id, that's just not implemented"
```
## Chunk
`SERVER_DOWNLOAD_FILE_CHUNK = 0x1001`
```csharp
*    byte[]  data       //4090 bytes of data or rest of the file
```

## Complete
`SERVER_DOWNLOAD_FILE_RESPONSE = 0xA004`
```csharp
1   byte    result
```

***

See also:
* [Silkroad DownloadServer Preview](http://www.stealthex.org/site/showthread.php?5412-Silkroad-DownloadServer-Preview)