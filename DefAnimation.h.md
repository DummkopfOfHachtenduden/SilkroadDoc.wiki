````c
#pragma once

#define ANI_VERSION             0x1000

#define ANI_POSE                0x3C

#define ANI_STAND1              0x00
#define ANI_STAND2              0x7A
#define ANI_STAND3              0x3D
#define ANI_STAND4              0x51

#define ANI_ATTREADY            0x06

#define ANI_TURN_L              0x18
#define ANI_TURN_R              0x19

#define ANI_SIT_DOWN            0x0D
#define ANI_SIT                 0x0E
#define ANI_STAND_UP            0x0F

#define ANI_DEFENCE             0x16

#define ANI_WALK                0x01
#define ANI_WALK_BACK           0x17
#define ANI_RUN                 0x07

#define ANI_ATTACK1             0x02
#define ANI_ATTACK2             0x05
#define ANI_ATTACK3             0x10
#define ANI_ATTACK4             0x11
#define ANI_ATTACK5             0xB7
#define ANI_ATTACK6             0xB8
#define ANI_ATTACK7             0xB9
#define ANI_ATTACK8             0xBA
#define ANI_ATTACK9             0xBE

#define ANI_REVOLUTION          0x27

#define ANI_SKILL_1             0x1A
#define ANI_SKILL_2             0x1B
#define ANI_SKILL_3             0x1C
#define ANI_SKILL_4             0x1D
#define ANI_SKILL_5             0x1E
#define ANI_SKILL_6             0x1F
#define ANI_SKILL_7             0x20
#define ANI_SKILL_8             0x21
#define ANI_SKILL_9             0x22
#define ANI_SKILL_10            0x23

#define ANI_SKILL_11            0x44
#define ANI_SKILL_12            0x45
#define ANI_SKILL_13            0x46
#define ANI_SKILL_14            0x47
#define ANI_SKILL_15            0x48
#define ANI_SKILL_16            0x49
#define ANI_SKILL_17            0x4A
#define ANI_SKILL_18            0x4B
#define ANI_SKILL_19            0x4C
#define ANI_SKILL_20            0x4D

#define ANI_SKILL_21            0x65
#define ANI_SKILL_22            0x66
#define ANI_SKILL_23            0x67
#define ANI_SKILL_24            0x68
#define ANI_SKILL_25            0x69
#define ANI_SKILL_26            0x6A
#define ANI_SKILL_27            0x6B
#define ANI_SKILL_28            0x6C
#define ANI_SKILL_29            0x6D
#define ANI_SKILL_30            0x6E
#define ANI_SKILL_31            0x6F
#define ANI_SKILL_32            0x70
#define ANI_SKILL_33            0x71
#define ANI_SKILL_34            0x72
#define ANI_SKILL_35            0x73
#define ANI_SKILL_36            0x74
#define ANI_SKILL_37            0x75
#define ANI_SKILL_38            0x76
#define ANI_SKILL_39            0x77
#define ANI_SKILL_40            0x78

#define ANI_SKILL_41            0x7B
#define ANI_SKILL_42            0x7C
#define ANI_SKILL_43            0x7D
#define ANI_SKILL_44            0x7E
#define ANI_SKILL_45            0x7F
#define ANI_SKILL_46            0x80
#define ANI_SKILL_47            0x81
#define ANI_SKILL_48            0x82
#define ANI_SKILL_49            0x83
#define ANI_SKILL_50            0x84
#define ANI_SKILL_51            0x85
#define ANI_SKILL_52            0x86
#define ANI_SKILL_53            0x87
#define ANI_SKILL_54            0x88
#define ANI_SKILL_55            0x89
#define ANI_SKILL_56            0x8A
#define ANI_SKILL_57            0x8B
#define ANI_SKILL_58            0x8C
#define ANI_SKILL_59            0x8D
#define ANI_SKILL_60            0x8E
#define ANI_SKILL_61            0x8F
#define ANI_SKILL_62            0x90
#define ANI_SKILL_63            0x91
#define ANI_SKILL_64            0x92
#define ANI_SKILL_65            0x93
#define ANI_SKILL_66            0x94
#define ANI_SKILL_67            0x95
#define ANI_SKILL_68            0x96
#define ANI_SKILL_69            0x97
#define ANI_SKILL_70            0x98
#define ANI_SKILL_71            0x99
#define ANI_SKILL_72            0x9A
#define ANI_SKILL_73            0x9B
#define ANI_SKILL_74            0x9C
#define ANI_SKILL_75            0x9D
#define ANI_SKILL_76            0x9E
#define ANI_SKILL_77            0x9F
#define ANI_SKILL_78            0xA0
#define ANI_SKILL_79            0xA1
#define ANI_SKILL_80            0xA2
#define ANI_SKILL_81            0xA3
#define ANI_SKILL_82            0xA4
#define ANI_SKILL_83            0xA5
#define ANI_SKILL_84            0xA6
#define ANI_SKILL_85            0xA7
#define ANI_SKILL_86            0xA8
#define ANI_SKILL_87            0xA9
#define ANI_SKILL_88            0xAA
#define ANI_SKILL_89            0xAB
#define ANI_SKILL_90            0xAC
#define ANI_SKILL_91            0xAD
#define ANI_SKILL_92            0xAE
#define ANI_SKILL_93            0xAF
#define ANI_SKILL_94            0xB0
#define ANI_SKILL_95            0xB1
#define ANI_SKILL_96            0xB2
#define ANI_SKILL_97            0xB3
#define ANI_SKILL_98            0xB4
#define ANI_SKILL_99            0xB5
#define ANI_SKILL_100           0xB6
                                
#define ANI_READY01             0x28
#define ANI_READY02             0x29
#define ANI_READY03             0x2A
#define ANI_READY04             0x2B
#define ANI_READY05             0x2C
                                
#define ANI_WAIT01              0x5B
#define ANI_WAIT02              0x5C
#define ANI_WAIT03              0x5D
#define ANI_WAIT04              0x5E
#define ANI_WAIT05              0x5F
                                
#define ANI_HAMMER              0xBB
#define ANI_HANDLOOF            0xBC
#define ANI_TROW                0xBD
#define ANI_MG_SSELF            0x13
#define ANI_MG_SOTHER           0x14
#define ANI_DAMAGE1             0x03
#define ANI_DAMAGE2             0x09
#define ANI_HELP                0x43
#define ANI_FIND                0x4E
#define ANI_STUN                0x4F
                                
#define ANI_DIE1                0x04
#define ANI_DIE1_RM             0x24
#define ANI_DIE2                0x12
#define ANI_DIE2_RM             0x25
                                
#define ANI_REVIVAL             0x79
                               
#define ANI_DOWN                0x3E
#define ANI_DOWN_RM             0x3F
#define ANI_DOWN_DAMAGE         0x40
#define ANI_DOWN_UP             0x41
#define ANI_DOWN_DIE            0x42
                                
#define ANI_PICK                0x26
#define ANI_CLICK               0x0A
                                
#define ANI_CB_YEONHWAN         0x0B
#define ANI_CB_2                0x0C
                                
#define ANI_ET_BYE              0x15
                                
#define ANI_EMOTION01           0x32
#define ANI_EMOTION02           0x33
#define ANI_EMOTION03           0x34
#define ANI_EMOTION04           0x35
#define ANI_EMOTION05           0x36
#define ANI_EMOTION06           0x37
#define ANI_EMOTION07           0x38
#define ANI_EMOTION08           0x39
#define ANI_EMOTION09           0x3A
#define ANI_EMOTION10           0x3B
                                
#define ANI_VENDOR01            0x50

#define ANI_SHOT                0xBF    //not implemented in vSRO
````