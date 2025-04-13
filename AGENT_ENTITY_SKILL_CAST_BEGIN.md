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
    4   uint    EntityDestination.UID
    if(Skill.CastType == SkillCastType.Attack)
    {
        1   byte    hasDamage
        if(hasDamage == 1)
        {
            1   byte    hitCount
            1   byte    targetCount
            for(Target)
            {
                4   uint    Target.UID
                4   uint    Target.SkillEffectFlag
                if( (Target.SkillEffectFlag & SkillEffectFlag.BLOCK) || (Target.SkillEffectFlag & SkillEffectFlag.CANCEL))
                    continue

                1   byte    Target.SkillDamageFlag
                3   uint    Target.Damage
                4   uint    unkUInt01
            }
        }
    }
}
```

See also:
* [[SkillCastType]]
* [[SkillEffectFlag]]
* [[SkillDamageFlag]]