`0x6316 - CLIENT_AGENT_CAS_SERVER_RESPONSE`
```csharp
4   uint    messageCount
foreach(message)
{
	4   uint    MessageID
	1   byte    casServerAction
	1   byte    result
}
```

See also:
* [[CASServerAction]]