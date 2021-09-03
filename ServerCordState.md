```cs
public enum ServerCordState : int
{
    /// <summary>
    /// Gray, Dashed
    /// </summary>
    Blind = 0,

    /// <summary>
    /// White
    /// </summary>
    Establishing = 1,

    /// <summary>
    /// Blue
    /// </summary>
    Stable = 2,

    /// <summary>
    /// Red, 2px
    /// </summary>
    Overloading = 3,

    /// <summary>
    /// Olive
    /// </summary>
    Sleeping = 4,

    /// <summary>
    /// Black
    /// </summary>
    Closing = 5,
}
```