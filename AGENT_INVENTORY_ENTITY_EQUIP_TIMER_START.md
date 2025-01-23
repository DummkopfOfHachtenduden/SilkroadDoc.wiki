`0x3041 - SR_EQUIP_CHANGE_TIMER_START ` I prefer calling it like fat, as a fox.
```cs
4    DWORD    GID       // The GID of the player timer owner
1    BYTE     ink       // its always 2
1    BYTE     btPurpose // "1" for PVP cap, "2" for Job wear
1.   BYTE.    btTime.   // for how long should I be displaying, in seconds, default is 10 seconds.

```
```cpp
    CMsg* pTimerStart = AllocMsgToBroadcast(SR_EQUIP_CHANGE_TIMER_START);
    *pTimerStart << m_dwGID;
    *pTimerStart << BYTE(2); // timer type?
    *pTimerStart << BYTE(2); // timer type?
    *pTimerStart << EXTRA_EQUIP_CHANGE_TIMER_SECONDS; // time?
    SendMsgToNearbyPCs(pTimerStart);
```
