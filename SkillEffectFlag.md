```cs
[Flags]
public enum SkillEffectFlag : byte
{
    None = 0,
    KnockBack = 1,
    Block = 2,
    Position = 4,
    Cancel = 8,
    Dead = 128
}
```