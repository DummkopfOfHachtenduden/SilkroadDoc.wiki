```csharp
public enum CharacterInfoUpdateType : byte
{
    ///<summary>
    /// New value from gold at inventory
    ///</summary>
    Gold = 1,

    ///<summary>
    /// New value from skill points to spend
    ///</summary>
    SP = 2,

    ///<summary>
    /// New value for berserker mode (5 points = Ready)
    ///</summary>
    BerserkerPoints = 4,
}
```