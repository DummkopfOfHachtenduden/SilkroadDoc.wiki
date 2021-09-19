Teleports the working camera to a specific positon and rotation.

## Parameter(s)
| Nr            | Name                  | Type    | Value range |
| ------------- | ------------          | ------- | ----------- |
| 1.            | RegionX               | int     | 0-255
| 2.            | RegionZ               | int     | 0-128
| 3.            | OffsetX               | float   | 0-1920
| 4.            | OffsetY               | float   | 0-1920
| 5.            | OffsetZ               | float   | 0-1920
| 6.            | RotationX (Pitch)     | float   | in radians (-2π to 2π)
| 7.            | RotationX (Yaw)       | float   | in radians (-2π to 2π)
| 8.            | RotationX (Roll)      | float   | in radians (-2π to 2π)
| 9.            | "Zoom"                | float   |

## Example:
`0.1 S_CameraTeleport 182 92 1061.41 45.03 1051.95 0.431 4.005 0 50`