```csharp
1   byte    ContentID                 // Locale
1   byte    divisionCount
foreach(Division)
{
    4   uint    Division.Name.Length
    *   string  Division.Name
    1   char    null                  //'0'
    
    1   byte    gatewayCount
    foreach(Gateway)
    {
        4   uint    IP.Length
        *   string  IP
        1   char    null              //'0'
    }
}
```