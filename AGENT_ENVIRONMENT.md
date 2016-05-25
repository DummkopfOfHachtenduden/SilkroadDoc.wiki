## Celestial position
`0x3020 - SERVER_AGENT_ENVIROMMENT_CELESTIAL_POSITION`
```csharp
4   uint    Character.UniqueID
2   ushort  Moonphase   //0-30
1   byte    Hour        //0-23
1   byte    Minute      //0-59
```

## Celestial update
`0x3027 - SERVER_AGENT_ENVIRONMENT_CELESTIAL_UPDATE`
```csharp
2   ushort  Moonphase   //0-30
1   byte    Hour        //0-23
1   byte    Minute      //0-59
```
***

## Weather request
`0x750E - CLIENT_AGENT_ENVIRONMENT_WEATHER_REQUEST`
```csharp
//Empty
```

## Weather update
`0x3809 - SERVER_AGENT_ENVIRONMENT_WEATHER_UPDATE`
```csharp
1   byte    WeatherType
1   byte    Intensity
```

***

See also:
* [[WeatherType]]