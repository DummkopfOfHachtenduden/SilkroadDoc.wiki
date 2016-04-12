```csharp
    /// <summary>
    /// 00489D5B  |. 83F8 14        CMP EAX,14                               ;  Switch (cases 0..14)
    /// </summary>
    public enum NewInterfaceType : int
    {
        CNIFMainFrame = 0,
        CNIFrame = 1,
        CNIFNormaltile = 2,
        CNIFStretch = 3,
        CNIFButton = 4,
        CNIFStatic = 5,
        CNIFEdit = 6,
        CNIFTextBox = 7,
        CNIFSlot = 8,
        CNIFLattice = 9,
        CNIFGauge = 10,
        CNIFCheckBox = 11,
        CNIFComboBox = 12,
        CNIFVirticalScroll = 13,
        CNIFPageManager = 14,
        CNIFBarWnd = 15,
        CNIFTabButton = 16,
        CNIFBothSidesGauge = 17,
        CNIFWnd = 18,
        CNIFSlideCtrl = 19,
        CNIFSpinButtonCtrl = 20,
    }
```

```assm
00489D6B  |> C78424 8000000>MOV DWORD PTR SS:[ESP+80],0F             ;  Case 0 of switch 00489D5B
00489DD3  |. 68 607DE100    PUSH sro_clie.00E17D60                   ;  ASCII "CNIFMainFrame"
00489E91  |. 68 708FE100    PUSH sro_clie.00E18F70                   ;  ASCII "interface\frame\mframe_wnd_"

0048A264  |> C78424 8000000>MOV DWORD PTR SS:[ESP+80],0F             ;  Case 1 of switch 00489D5B
0048A2CC  |. 68 F08FE100    PUSH sro_clie.00E18FF0                   ;  ASCII "CNIFrame"
0048A390  |. 68 FC8FE100    PUSH sro_clie.00E18FFC                   ;  ASCII "interface\inventory\int_window_"

0048A143  |> 6A 00          PUSH 0                                   ;  Case 2 of switch 00489D5B
0048A15E  |. 68 B08FE100    PUSH sro_clie.00E18FB0                   ;  ASCII "CNIFNormaltile"
0048A20F  |. 68 C08FE100    PUSH sro_clie.00E18FC0                   ;  ASCII "interface\ifcommon\bg_tile\com_bg_tile_b.ddj"

0048A3EB  |> 6A 00          PUSH 0                                   ;  Case 3 of switch 00489D5B
0048A417  |. 68 1C90E100    PUSH sro_clie.00E1901C                   ;  ASCII "CNIFStretch"
0048A4BB  |. 68 888CE100    PUSH sro_clie.00E18C88                   ;  ASCII "interface\ifcommon\com_blacksquare_"
0049B073  |. 68 8477E100    PUSH sro_clie.00E17784                   ;  ASCII "left_down.ddj"
0049B091  |. 68 9477E100    PUSH sro_clie.00E17794                   ;  ASCII "right_down.ddj"
0049B0AF  |. 68 A477E100    PUSH sro_clie.00E177A4                   ;  ASCII "right_up.ddj"
0049B0D6  |. 68 B477E100    PUSH sro_clie.00E177B4                   ;  ASCII "left_up.ddj"
0049B10B  |. 68 D077E100    PUSH sro_clie.00E177D0                   ;  ASCII "right_side.ddj"
0049B129  |. 68 D077E100    PUSH sro_clie.00E177D0                   ;  ASCII "right_side.ddj"
0049B147  |. 68 EC77E100    PUSH sro_clie.00E177EC                   ;  ASCII "left_side.ddj"
0049B16B  |. 68 EC77E100    PUSH sro_clie.00E177EC                   ;  ASCII "left_side.ddj"

00489FB7  |> C78424 8000000>MOV DWORD PTR SS:[ESP+80],0F             ;  Case 4 of switch 00489D5B
0048A01F  |. 68 E874E100    PUSH sro_clie.00E174E8                   ;  ASCII "CNIFButton"
0048A0EA  |. 68 8C8FE100    PUSH sro_clie.00E18F8C                   ;  ASCII "interface\ifcommon\com_button.ddj"

00489EEC  |> 6A 00          PUSH 0                                   ;  Case 5 of switch 00489D5B
00489F07  |. 68 6485E100    PUSH sro_clie.00E18564                   ;  ASCII "CNIFStatic"

0048A510  |> 6A 00          PUSH 0                                   ;  Case 6 of switch 00489D5B
0048A529  |. 68 F87FE100    PUSH sro_clie.00E17FF8                   ;  ASCII "CNIFEdit"

0048A53E  |> 6A 00          PUSH 0                                   ;  Case 7 of switch 00489D5B
0048A557  |. 68 2084E100    PUSH sro_clie.00E18420                   ;  ASCII "CNIFTextBox"

0048A56C  |> C74424 64 0F00>MOV DWORD PTR SS:[ESP+64],0F             ;  Case 8 of switch 00489D5B
0048A5D1  |. 68 8481E100    PUSH sro_clie.00E18184                   ;  ASCII "CNIFSlot"

0048A67E  |> 6A 00          PUSH 0                                   ;  Case 9 of switch 00489D5B
0048A699  |. 68 2890E100    PUSH sro_clie.00E19028                   ;  ASCII "CNIFLattice"
0048A748  |. 68 3490E100    PUSH sro_clie.00E19034                   ;  ASCII "interface\ifcommon\lattice_window\com_lattice_"

0048A781  |> 6A 00          PUSH 0                                   ;  Case A of switch 00489D5B
0048A79C  |. 68 6490E100    PUSH sro_clie.00E19064                   ;  ASCII "CNIFGauge"
0048A857  |. 68 7090E100    PUSH sro_clie.00E19070                   ;  ASCII "interface\playerminiinfo\pmi_hp.ddj"

0048A8B3  |> 6A 00          PUSH 0                                   ;  Case B of switch 00489D5B
0048A8CE  |. 68 3088E100    PUSH sro_clie.00E18830                   ;  ASCII "CNIFCheckBox"
0048A95F  |. 68 9490E100    PUSH sro_clie.00E19094                   ;  ASCII "interface\ifcommon\com_checkbutton02_on.ddj"

0048A99C  |> 6A 00          PUSH 0                                   ;  Case C of switch 00489D5B
0048A9B5  |. 68 488CE100    PUSH sro_clie.00E18C48                   ;  ASCII "CNIFComboBox"

0048A9CA  |> 6A 00          PUSH 0                                   ;  Case D of switch 00489D5B
0048A9E3  |. 68 C090E100    PUSH sro_clie.00E190C0                   ;  ASCII "CNIFVirticalScroll"

0048A9F8  |> 6A 00          PUSH 0                                   ;  Case E of switch 00489D5B
0048AA13  |. 68 C48AE100    PUSH sro_clie.00E18AC4                   ;  ASCII "CNIFPageManager"

0048AA2F  |> C78424 8000000>MOV DWORD PTR SS:[ESP+80],0F             ;  Case F of switch 00489D5B
0048AA97  |. 68 3076E100    PUSH sro_clie.00E17630                   ;  ASCII "CNIFBarWnd"

0048AB2B  |> 6A 00          PUSH 0                                   ;  Case 10 of switch 00489D5B
0048AB46  |. 68 B07EE100    PUSH sro_clie.00E17EB0                   ;  ASCII "CNIFTabButton"
0047A594  |> 68 C07EE100    PUSH sro_clie.00E17EC0                   ;  ASCII "on.ddj"
0047A5BC  |. 68 C87EE100    PUSH sro_clie.00E17EC8                   ;  ASCII "off.ddj"
0047A5DB  |. 68 D07EE100    PUSH sro_clie.00E17ED0                   ;  ASCII "disable.ddj"

0048ABC5  |> 6A 00          PUSH 0                                   ;  Case 11 of switch 00489D5B
0048ABDE  |. 68 A882E100    PUSH sro_clie.00E182A8                   ;  ASCII "CNIFBothSidesGauge"

0048AD1E  |> C74424 64 0F00>MOV DWORD PTR SS:[ESP+64],0F             ;  Case 12 of switch 00489D5B
0048AD83  |. 68 3473E100    PUSH sro_clie.00E17334                   ;  ASCII "CNIFWnd"

0048ABF3  |> 6A 00          PUSH 0                                   ;  Case 13 of switch 00489D5B
0048AC0E  |. 68 D490E100    PUSH sro_clie.00E190D4                   ;  ASCII "CNIFSlideCtrl"
0048AC95  |. 68 E490E100    PUSH sro_clie.00E190E4                   ;  ASCII "interface\recovery\re_selectbar.ddj"

0048ACF0  |> 6A 00          PUSH 0                                   ;  Case 14 of switch 00489D5B
0048AD09  |. 68 0891E100    PUSH sro_clie.00E19108                   ;  ASCII "CNIFSpinButtonCtrl"
```