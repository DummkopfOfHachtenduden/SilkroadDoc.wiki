
`0x70E2 - SERVER_AGENT_JOB_LEAVE_REQ`
```csharp
4 DWORD dwNPCTalkingGID
```

`0xB0E2 - SERVER_AGENT_JOB_LEAVE_ACK`
```csharp
1 BYTE btResult
if (btResult == 2) { // failed
    2 WORD error_code
    end;
}
// end
```

# fox?