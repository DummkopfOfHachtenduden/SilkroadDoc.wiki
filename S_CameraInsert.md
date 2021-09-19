Inserts keyframes into a the working camera to be played back.

## Parameter(s)
| Nr  | Name              | Type    | Value range |
| ----| ------------      | ------- | ----------- |
| 1.  | KeyTime           | float   |
| 2.  | RegionX           | int     | 0-255
| 3.  | RegionZ           | int     | 0-128
| 4.  | OffsetX           | float   | 0-1920
| 5.  | OffsetY           | float   | 0-1920
| 6.  | OffsetZ           | float   | 0-1920
| 7.  | RotationX (Pitch) | float   | -2π (-𝜏) to 2π·(𝜏)
| 8.  | RotationX (Yaw)   | float   | -2π (-𝜏) to 2π·(𝜏)
| 9.  | RotationX (Roll)  | float   | -2π (-𝜏) to 2π·(𝜏)
| 10. | "Zoom"            | float   |

## Example(s)
`0.2 S_CameraInsert 17.0 78 105 4754.8 313.8 784 -0.166 3.604 1.041 10`