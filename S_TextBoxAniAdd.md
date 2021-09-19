Animates adding Text to an animated CIFTextBox.

## Parameters
| Nr.           | Name                  | Type    | Value range         |
| ------------- | ------------          | ------- | ----------------    |
| 1.            | TextBoxName           | string  | 
| 6.            | DelayPerCharacter     | float   | in seconds
| 6.            | FontIndex             | int     | 0 - 4
| 7.            | Color.R               | int     | 0 - 255
| 8.            | Color.G               | int     | 0 - 255
| 9.            | Color.B               | int     | 0 - 255
| 11.           | Text                  | string  | "Text" or *SN_STRING

# Example(s)
`1.1 S_TextBoxAniAdd tex01 0.05 4 255 255 255 *SN_TALK_QNO_TQ_BAEKRYEONG_10_06`
`9.0 S_TextBoxAniAdd tex01 0.05 4 255 255 0 *SN_TALK_QNO_TQ_BAEKRYEONG_10_04`