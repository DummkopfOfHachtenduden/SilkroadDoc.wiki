```csharp
[Flags]
public enum GuildPermissionsFlags : uint
{
    None = 0,
    Join = 1,
    Kick = 2,
    UnionChat = 4,
    Storage = 8,
    Notice = 16,
    All = Join | Kick | UnionChat | Storage | Notice,
    Master = uint.MaxValue
}