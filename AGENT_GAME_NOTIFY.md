### RESPONSE
`0x300C - GlobalMessage`
```csharp
1   byte    result
if(result)
{
    switch(result) {
        case 0x05: // unique spawned
            1   byte    result
            2   dword   model
        break;
        case 0x06: // unique killed
            2   dword   model
         break;
    }
}
```