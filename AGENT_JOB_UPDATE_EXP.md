`0x30E6 - SERVER_AGENT_JOB_UPDATE_EXP`
```csharp
1   byte    JobState
1   byte    JobRankType //Maybe? Really not sure, but most of the time is 1 (haven't seen it beeing 0)
4   uint    JobExp //This job EXP is the new TOTAL exp your char has
```

See also:
* [[JobState]]
* [[JobRankType]]