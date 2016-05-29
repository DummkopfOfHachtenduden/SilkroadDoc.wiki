## Client request
`0x6314 - CLIENT_AGENT_CAS_CLIENT_REQUEST`
```csharp
1   byte    casClientAction
switch(CASClientAction)
{
	case CASClientAction.SubmitHelpRequest:
		2   ushort  ShardID
		1   byte    RequestedCategory
		2   ushort  MailAdress.Length
		*   string  MailAdress
		4   uint    UserJID
		2   ushort  CharName.Length
		*   string  CharName
		2   ushort  TgtCharName.Length
		*   string  TgtCharName
		2   ushort  Statement.Length
		*   string  Statement
		2   ushort  ChatLog.Length
		*   string  ChatLog
	break;

	case CASClientAction.RequestCompletedHelpRequests: 
		2   ushort  CharName.Length
		*   string  CharName
	break;
	
	case CASClientAction.DeleteCompletedHelpRequest:
		4   uint    Serial
	break;
	
	case CASClientAction.AcceptGMCall:
	case CASClientAction.RefuseGMCall:
		4   uint    CallID
	break;
}
```

## Client response
`0xA314 - SERVER_AGENT_CAS_CLIENT_RESPONSE`
```csharp
1   byte    casClientAction
1   byte    result
if(result == 0x01)
{
	switch(casClientAction)
	{
		case CASClientAction.RequestCompletedRequests:
			1   byte    completedHelpRequestCount
			foreach(helpRequest)
			{
				4		uint    helpRequest.Serial
				20		char[]  helpRequest.ProcessedGM
				1024    char[]  helpRequest.Answer
				2		ushort  helpRequest.ProcessDate.Year
				2   	ushort  helpRequest.ProcessDate.Month
				2   	ushort  helpRequest.ProcessDate.Day
				2   	ushort  helpRequest.ProcessDate.Hour
				2   	ushort  helpRequest.ProcessDate.Minute
				2   	ushort  helpRequest.ProcessDate.Second
				2   	ushort  helpRequest.ProcessDate.Microsecond
				1   	byte    helpRequest.unkByte0 //btUserChecked? -> check != 0
			}
		break;
		
		case CASClientAction.DeleteCompletedHelpRequest
			4	uint	Serial
		break;
		
		case CASClientAction.AcceptGMCall:
		case CASClientAction.RefuseGMCall:
			4	uint	CallID
		break;		
	}
}
else if(result == 0x02)
{
	1   byte    errorCode
}
```

***

## Server request
`0x6315 - SERVER_AGENT_CAS_SERVER_REQUEST`
```csharp
4   uint    messageCount
foreach(message)
{
	4   uint    message.ID
	1   byte    casServerAction
	switch(casServerAction)
	{
		case CASServerAction.NotifyCompletedRequest:
			2   ushort  CharName.Length
			*   string  CharName
			4   uint    Serial
			2   ushort  ProcessedGM.Length
			*   string  ProcessedGM
			2   ushort  Answer.Length
			*   string  Answer
			2   ushort  ProcessDate.Year
			2   ushort  ProcessDate.Month
			2   ushort  ProcessDate.Day
			2   ushort  ProcessDate.Hour
			2   ushort  ProcessDate.Minute
			2   ushort  ProcessDate.Second
			2   ushort  ProcessDate.Microsecond
		break;
		
		case CASServerAction.CreateGMCall:
		case CASServerAction.SendGMCallMessage:
		case CASServerAction.EndGMCallSession:		
			4   uint    CallID
			if(casServerAction == CASServerAction.CreateGMCall)
			{
				2   ushort  GameMasterName.Length
				*   string  GameMasterName
			}
			else if(casServerAction == CASServerAction.SendGMCallMessage)
			{
				2   ushort  Message.Length
				*   string  Message   
			}
		break;
	}
}
```

# Server response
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

*** 

See also:
* [[CASCategory]]
* [[CASClientAction]]
* [[CASServerAction]]
* [[CASErrorCode]]
