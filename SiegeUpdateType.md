```cs
public enum SiegeUpdateType : byte
{
    Info = 0,
    
    //UIIT_MSG_FORT_WAR_BEFOREBEGIN
    //It is [%d] minutes before start of the fortress war.
    BeginIn30 = 1,
    
    //UIIT_MSG_FORT_WAR_BEGIN
    //The fortress war has just started.
    Begin = 2,
    
    //UIIT_MSG_FORT_WAR_BEFOREEND
    //It is [%d] minutes before end of the fortress war.
    EndIn30 = 3,
    EndIn20 = 4,
    EndIn10 = 5,

    //UIIT_MSG_FORT_WAR_END
    //The fortress war has just ended.
    Ended = 6,
    
    TaxRate = 7,
    
    //UIIT_MSG_FORT_WAR_CONQUER
    //[%s] guild occupied [%s].
    Occupied = 8,
    
    //UIIT_MSG_FORT_WAR_BEFOREEND
    //It is [%d] minutes before end of the fortress war.
    EndIn1 = 9,
    
    //UIIT_MSG_FORT_STRUCTURE_STATUS_CANCEL
    //All of the seals protecting Fortress Heart is now being removed. You can attack Fortress Heart in a minute.	
    SealDestroyed = 10, 
    
    StructureState = 11,
    
    //Note: message depends on ApplicationType
    //UIIT_MSG_FORT_OFFICIAL_WARAPPLY_COMPLETE
    //[%s] Your application for occupation is completed.
    //UIIT_MSG_FORT_OFFICIAL_UNIONAPPLY_COMPLETE
    //[%s] Your application for defending is completed.
    ApplicationApply = 12,
    
    //Note: message depends on ApplicationType
    //UIIT_MSG_FORT_OFFICIAL_WARAPPLY_CANCEL
    //[%s] The application for occupation is cancelled.
    //UIIT_MSG_FORT_OFFICIAL_UNIONAPPLY_CANCEL
    //[%s] The application for defending is cancelled.
    ApplicationCancel = 13,
    
    //UIIT_MSG_FORT_BATTLERANK_GRANT
    //[%s] acquired position [%s].    
    BattleRank = 14,
    
    StructureInfo = 15,
    
    DefendingGuilds = 16,
    
    BattleRecord = 17, 
    
    EmployedNPC = 18,
    
    //UIIT_STT_FORT_REWARD_MESSAGE_MASTER
    //Reward item has been given out to you.
    Reward = 19,
    
    //UIIT_STT_FORT_REWARD_MESSAGE_MASTER
    //Reward item has been given out to you.
    Reward2 = 20, //This has been reverse engineered, not found when testing.
    
    //UIIT_MSG_FORTRESS_DUNGEON_CREATE_COMPLATE_MSG
    //Fortress Instance Dungeon has been generated.
    DungeonGenerated = 21,
      
    //UIIT_MSG_FORTRESS_DUNGEON_CLOSE_COMPLATE_MSG
    //Fortress Instance Dungeon has been removed.
    DungeonRemoved = 22,
    
    TaxPeriodBegin = 49,
    TaxPeriodEnd = 50,
    ApplicationPeriodBegin = 51,
    ApplicationPeriodEnd = 52,   
}
```