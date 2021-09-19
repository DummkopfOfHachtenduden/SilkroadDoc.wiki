Changes the motion state of a script object.

## Parameters
| Nr.           | Name                  | Type    | Value range      |
| ------------- | ------------          | ------- | ---------------- |
| 1.            | ObjectID              | string  | ObjID or *player |
| 2.            | MotionState           | int     | 0 - 3 |

## Example(s)
`3.0 S_ObjectMotionState obj01 3`

| MotionState | Description
| ----------- | -----------
| 0           | Stand
| 1           | Walk
| 2           | Run
| 3           | Sit
