```csharp
4	uint	Version
4	uint	EntryCount

for(int i = 0; i < EntryCount; i++)
{
	1	byte	CharName.Length
	*	string	CharName
}
```