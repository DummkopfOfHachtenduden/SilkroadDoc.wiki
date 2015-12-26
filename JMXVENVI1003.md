```csharp
12  string  Header                                          //JMXVENVI1003
4   uint    EnvironmentCount
2   ushort  unkUShort0

for (int i = 0; i < EnvironmentCount; i++)
{
    2   ushort  Environment.ID
    4   uint    Environment.Name.Length
    *   string  Environment.Name
    4   uint    Environment.unkUInt0
    4   uint    Environment.unkUInt1
    
    for (int fncIndex = 0; fncIndex < 16; fncIndex++)
    {
        4   uint    graphPointCount
        for (int graphIndex = 0; graphIndex < graphPointCount; graphIndex++)
        {
            if (fncIndex == 7 ||
                fncIndex == 8 ||
                fncIndex == 10 ||
                fncIndex == 11 ||
                fncIndex == 12 ||
                fncIndex == 15)
            {
                4   float   value
                4   float   positionOnGraph                 //0.0 -> 1.0
            }
            else
            {
                4   float   value.X
                4   float   value.Y
                4   float   value.Z
                4   float   positionOnGraph                 //0.0 -> 1.0
            }            
        }
    }
}

4   uint    groupCount
for (int i = 0; i < groupCount; i++)
{
    4   uint    group.Name.Length
    *   string  group.Name
    2   ushort  unkUShort1
    2   ushort  unkUShort2
    2   ushort  unkUShort3
    2   ushort  unkUShort4
    2   ushort  unkUShort5
    2   ushort  unkUShort6
    
    4   uint    entryCount
    for (int ii = 0; ii < entryCount; ii++)
    {
        4   uint    entry.Name.Length
        *   string  entry.Name
        2   ushort  unkUShort7
        2   ushort  unkUShort8
        2   ushort  unkUShort9
        2   ushort  unkUShort10
        2   ushort  unkUShort11
        2   ushort  unkUShort12
        2   ushort  unkUShort13
        2   ushort  unkUShort14        
    }    
}
```

***

A google translated list of the entries because most of them are in Korean.
```
Root(Environment)
	장안              //Jangan
	Env6
	Env7
	Env8
	Env13
	장안              //Jangan
	Env17
Env22
	돈황              //Donhwang
돈황마을        //Dunhuang Stadt
	호탄필드            //Khotan fields
호탕          //Hotang
	Ruin
	타클라마칸           //Taklamakan
저지대         //Low Countries
	장안필드            //Jangan fields
	진시황릉            //Qin-Shi Tomb
	황하물-장안          //Sulphide - Jangan
	장안필드            //Jangan fields
	묘지              //Cemetry
	늪               //swamp
	호혈산             //San hohyeol
	x
Env34
	돈황필드            //Dunhuang fields
	돈황필드            //Dunhuang fields
	타림분지            //Tarim Basin
	타림계곡a           //Tarim valley a
토귀마을        //Pottery village    
	카라코람            //Karakoram
	카라코람            //Karakoram
카라코람입구      //Entrance Karakoram    
	도적              //thief
Env19
	로그인             //login
로그인         //login
	Rock Mt
rock fld
	타클터널            //Takeul tunnel
	터널              //Tunnel
Env41
	동유럽             //Eastern
	Env28
	유피테르            //Yupitereu
	Env30
	Env31
	Env32
	마을              //Town
	거울유피테르_슬픔숲      //_ Mirror yupitereu sorrow forest
거울유피테르      //Mirror yupitereu
	소아시아            //Asia Minor
	이블오더            //Evil Order
	해안가             //Waterfront    
	카파토피아           //Cappadocia
	하란              //Haran
	아라라트필드          //Ararat fields
원형극장        //amphitheatre
	중앙아시아           //Central Asia
	Env42
	필드              //field
마을          //Town
	Dun
	레이드2            //Raid
	레이드1            //Raid
	공중정원            //Public Gardens
	마야              //Maya
	만리장성            //the great Wall
	난파선             //wreck
잉카          //Inca
	알렉산드리아          //Alexandria
	상인헌터마을          //Traders Village Hunter
	도적마을            //Rogue Town
필드          //field
	Arabia
	카크              //Kakeu
	협곡              //gorge
바그다드도시      //Baghdad city
```