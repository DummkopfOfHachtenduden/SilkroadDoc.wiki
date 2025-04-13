`0xB071 - SERVER_AGENT_ENTITY_SKILL_CAST_END`
```cs
1   byte    result
if(result == 1)
{
    4   uint    Skill.UID
    4   uint    EntityDestination.UID
    1   byte    hasDamage
    if(hasDamage == 1)
    {
        1   byte    hitCount
        1   byte    targetCount
        for(Target)
        {
            4   uint    Target.UID
            4   uint    Target.SkillEffectFlag
            if( (Target.SkillEffectFlag & SkillEffectFlag.Block) || (Target.SkillEffectFlag & SkillEffectFlag.Cancel))
                continue

            1   byte    Target.SkillDamageFlag
            3   uint    Target.Damage
            4   uint    unkUInt01
        }
    }
}
```

See also:
* [[SkillEffectFlag]]
* [[SkillDamageFlag]]