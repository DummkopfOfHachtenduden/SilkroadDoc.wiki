`0xB070 - SERVER_AGENT_ENTITY_SKILL_CAST_BEGIN`
```cs
1   byte    result
if(result == 1)
{
    1   byte    Skill.CastType
    1   byte    unkByte01
    4   uint    Skill.ID
    4   uint    EntitySource.UID
    4   uint    Skill.UID
    4   uint    EntityTarget.UID
    ...
}
```

See also:
* [[SkillEffectFlag]]
* [[DamageFlag]]