`0x30BF - SERVER_AGENT_ENTITY_STATE_UPDATE`

```cs
4   uint    Entity.UID
1   byte    updateType
if(updateType == EntityStateUpdateType.LifeState)
{
    1   byte    bodyStateType
}
else if(updateType == EntityStateUpdateType.GameState)
{
    1   byte    gameStateType
}
else if(updateType == EntityStateUpdateType.CombatState)
{
    1   byte    combatStateType
}
else if(updateType == EntityStateUpdateType.InCombat)
{
    1   bool    isInCombat
}
```

See also:
* [[EntityStateUpdateType]]
* [[EntityLifeStateType]]
* [[EntityGameStateType]]
* [[EntityCombatStateType]]