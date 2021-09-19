Plays an animation on a script object.

## Parameters
| Nr.           | Name                  | Type    | Value range      |
| ------------- | ------------          | ------- | ---------------- |
| 1.            | ObjectID              | string  | ObjID or *player |
| 2.            | AnimationBlending     | enum    | *SCR_ANI_NOBLEND or *SCR_ANI_BLEND |
| 3.            | AnimationSpeed        | float   | |
| 4.            | AnimationIndex        | string  | *ANI_ |

## Example(s)
`2.4 S_ObjectAniToIndex obj03 *SCR_ANI_BLEND 0.5 *TURN_L`

## See also
[AnimationIndex](AnimationIndex.md)