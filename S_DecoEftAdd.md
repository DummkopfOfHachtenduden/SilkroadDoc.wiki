Creates an effect attached to a script object.

## Parameters
| Nr.           | Name                  | Type    | Value range         |
| ------------- | ------------          | ------- | ----------------    |
| 1.            | ObjectID              | string  | ObjectID or *player |
| 2.            | OffsetX               | float   | 0 - 1920 |
| 3.            | OffsetY               | float   | 0 - 1920 |
| 4.            | OffsetZ               | float   | 0 - 1920 |
| 5.            | Loop                  | bool    | 0 or 1
| 6.            | Scale                 | float   | |
| 7.            | InitialDelay          | float   | in seconds |
| 8.            | ParticlePath          | string  | "path\to\particle.efp"
| 9.            | BoneName              | string  | "BoneName"

`6.1 S_DecoEftAdd obj00 0 25 0 1 1.2 0 "monster\Eu\skill\skill_whitesnake_ac5_blueglass_hit.efp" "BIP01"`

## See also
* [S_DecoEftClear](S_DecoEftClear.md)