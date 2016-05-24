# Silkroad Developer Wiki
This wiki is designed to provide information to developers regarding file *formats* and *packets* used in Silkroad Online.
All *formats* and *packets* are based on vSRO 1.88.

# Table of content
- 1.0 - [[Formats|Home#formats]]
   - 1.1 - [[Format relations|Home#format-relations]]
   - 1.2 - [[Current formats|Home#current-formats]]
   - 1.3 - [[Obsolete formats|Home#obsolete-formats]]
- 2.0 - [[Packets|Home#packets]]
   - 2.1 - [[Global packets|Home#global-packets]]
   - 2.2 - [[Gateway packets|Home#gateway-packets]]
   - 2.3 - [[Download packets|Home#download-packets]]
   - 2.4 - [[Agent packets|Home#agent-packets]]

# Formats
There are numerus file formats designed by Joymax to fulfill specific jobs in their self-written engine.
You can see how (most of them) relate to each other on the image below.

## Format relations
[![Thumbnail](http://i.imgur.com/TXtW62ql.png)](http://i.imgur.com/TXtW62q.png "Click to see fullscreen version")

## Current formats
The following table contains all formats and their specific version currently used.

File extension               | Header                           | Structure    | Status 
---------------------------- | -------------------------------- | -----------  | ---------- 
Pack File (*.pk2)            | [[JoyMax File Manager!|JMXPACK]] | **Complete** | **100%**
Nav Mesh File (*.nvm)        | [[JMXVNVM 1000|JMXVNVM-1000]]    | Incomplete   | 95%
Dungeon File (*.dof)         | [[JMXVDOF 0101|JMXVDOF-0101]]    | **Complete**   | _Debug_
Resource (*.bsr)             | [[JMXVRES 0109|JMXVRES-0109]]    | Incomplete   | 90%
Compound  (*.cpd)            | [[JMXVCPD 0101|JMXVCPD-0101]]    | **Complete** | _Debug_
Mesh (*.bms)                 | [[JMXVBMS 0110|JMXVBMS-0110]]    | **Complete** | _Debug_
Material (*.bmt)             | [[JMXVBMT 0102|JMXVBMT-0102]]    | **Complete** | _Debug_
Texture (*.ddj)              | [[JMXVDDJ 1000|JMXVDDJ-1000]]    | **Complete** | **100%**
MapObject (*.o2)             | [[JMXVMAPO1001|JMXVMAPO1001]]    | **Complete** | _Debug_
MapMesh (*.m)                | [[JMXVMAPM1000|JMXVMAPM1000]]    | **Complete** | _Debug_
MapTexture (*.t)             | [[JMXVMAPT1001|JMXVMAPT1001]]    | **Complete** | _Debug_
Map Project Info (*.mfo)     | [[JMXVMFO 1000|JMXVMFO-1000]]    | **Complete** | **100%**
Map Info Files (*.ifo)       | [[JMXVENVI1003|JMXVENVI1003]]    | **Complete** | _Debug_
Map Info Files (*.ifo)       | [[JMXVOBJI1000|JMXVOBJI1000]]    | **Complete** | **100%**
Map Info Files (*.ifo)       | [[JMXVOBJL1000|JMXVOBJL1000]]    | **Complete** | **100%**
Map Info Files (*.ifo)       | [[JMXV2DTI1001|JMXV2DTI1001]]    | **Complete** | **100%**
Skeleton (*.bsk)             | [[JMXVBSK 0101|JMXVBSK-0101]]    | **Complete** | _Debug_
Animation (*.ban)            | [[JMXVBAN 0102|JMXVBAN-0102]]    | **Complete** | _Debug_
Particle (*.efp)             | [[JMXVEFF 0011|JMXVEFF-0011]]    | Incomplete   | 5%
AI_NAVIGATION (*.dat)   | [[AINavData|AINavData]]          | Incomplete   | 50%
Silkroad Version (SV.T)      | [[SV.T|SVT]]                     | **Complete** | **100%**
NewInterface (*.2dt)         | [[CNIF|NewInterface]]            | **Complete** | _Debug_

## Obsolete formats
The following table contains file formats I found being obsolete. The open beta client might still use some of these formats.

File extension               | Header                           | Structure    | Status 
---------------------------- | -------------------------------- | -----------  | ---------- 
~~Resource (*.bsr)~~         | ~~[[JMXVRES 0107|JMXVRES-0107]]~~    | ~~Obsolete~~| ~~Obsolete~~
~~Resource (*.bsr)~~         | ~~[[JMXVRES 0108|JMXVRES-0108]]~~    | ~~Obsolete~~| ~~Obsolete~~
~~Mesh (*.bms)~~             | ~~[[JMXVBMS 0109|JMXVBMS-0109]]~~    | ~~Obsolete~~ | ~~Obsolete~~
~~MapObject (*.o)~~          | ~~[[JMXVMAPO1000|JMXVMAPO1000]]~~    | ~~Obsolete~~| ~~Obsolete~~
~~Map Info Files (*.ifo)~~   | ~~[[JMXVCAMR1002|JMXVCAMR1002]]~~    | ~~Obsolete~~| ~~Obsolete~~
~~Animation (*.ban)~~        | ~~[[BAN|BAN]]~~                      | ~~Obsolete~~| ~~Obsolete~~
~~Animation (*.ban)~~        | ~~[[JMXVBAN 0101|JMXVBAN-0101]]~~    | ~~Obsolete~~ | ~~Obsolete~~
~~Particle (*.efp)~~        | ~~[[JMXVEFF 0010|JMXVEFF 0010]]~~    | ~~Obsolete~~ | ~~Obsolete~~

***

# Packets
## Global packets
Packets used when communicating with any server (globally used).

Opcode | Direction | Name |
------ | --------- | ---- |
0x5000 | S → C | SERVER_GLOBAL_HANDSHAKE_SETUP_CHALLENGE
0x5000 | C → S | CLIENT_GLOBAL_HANDSHAKE_RESPONSE
0x9000 | C → S | CLIENT_GLOBAL_HANDSHAKE_ACCEPT
0x2001 | S → C | SERVER_GLOBAL_MODULE_IDENTIFICATION
0x2001 | C → S | CLIENT_GLOBAL_MODULE_IDENTIFICATION
0x2002 | C → S | CLIENT_GLOBAL_MODULE_KEEP_ALIVE
0x600D | Both   | CROSS_GLOBAL_MASSIVE_MESSAGE

![Global packet flow](http://i.imgur.com/qV6nLtd.png?1)

## Gateway packets
Packets used when communicating with GatewayServer

### Patch
 Opcode | Direction | Name |
------ | --------- | ---- |
0x6100 | C → S | CLIENT_GATEWAY_PATCH_REQUEST
0xA100 | S → C | SERVER_GATEWAY_PATCH_RESPONSE

### Notice (News)
Opcode | Direction | Name |
------ | --------- | ---- |
0x6104 | C → S | CLIENT_GATEWAY_NOTICE_REQUEST
0xA104 | S → C | SERVER_GATEWAY_NOTICE_RESPONSE

### Shards (Server list)
Opcode | Direction | Name |
------ | --------- | ---- |
0x6106 | C → S | CLIENT_GATEWAY_SHARD_LIST_PING_REQUEST
0xA106 | S → C | SERVER_GATEWAY_SHARD_LIST_PING_RESPONSE
0x6101 | C → S | CLIENT_GATEWAY_SHARD_LIST_REQUEST
0xA101 | S → C | SERVER_GATEWAY_SHARD_LIST_RESPONSE

### Login
Opcode | Direction | Name |
------ | --------- | ---- |
0x6102 | C → S | CLIENT_GATEWAY_LOGIN_REQUEST
0x2322 | S → C | SERVER_GATEWAY_LOGIN_IBUV_CHALLENGE
0x6323 | C → S | CLIENT_GATEWAY_LOGIN_IBUV_CONFIRM_REQUEST
0xA323 | S → C | SERVER_GATEWAY_LOGIN_IBUV_CONFIRM_RESPONSE
0xA102 | S → C | SERVER_GATEWAY_LOGIN_RESPONSE

![GatewayServerFlow](http://i.imgur.com/LJ8gtog.png)
## Download packets
Packets used when communicating with DownloadServer

Opcode | Direction | Name |
------ | --------- | ---- |
0x6004 | C → S | CLIENT_DOWNLOAD_FILE_REQUEST
0x1001 | S → C | CLIENT_DOWNLOAD_FILE_DATA_CHUNK
0xA004 | C → S | CLIENT_DOWNLOAD_FILE_COMPLETE

![DownloadServer_PacketFlow](http://i.imgur.com/quEGBew.png)

## Agent packets
Packets used when communicating with AgentServer (dispatched to GameServer)


### Authentication
Opcode | Direction | Name |
------ | --------- | ---- |
0x6103 | C → S | CLIENT_AGENT_AUTH_REQUEST
0xA103 | S → C | SERVER_AGENT_AUTH_RESPONSE

### Logout
Opcode | Direction | Name |
------ | --------- | ---- |
0x7005 | C → S | CLIENT_AGENT_LOGOUT_REQUEST
0xB005 | S → C | SERVER_AGENT_LOGOUT_RESPONSE
0x7006 | C → S | CLIENT_AGENT_LOGOUT_CANCEL_REQUEST
0xB006 | S → C | SERVER_AGENT_LOGOUT_CANCEL_RESPONSE
0x300A | S → C | SERVER_AGENT_LOGOUT_SUCESS

### Environment
Opcode | Direction | Name |
------ | --------- | ---- |
0x3020 | S → C | SERVER_AGENT_ENVIRONMENT_CELESTIAL_POSITION
0x3027 | S → C | SERVER_AGENT_ENVIRONMENT_CELESTIAL_UPDATE
0x750E | C → S | CLIENT_AGENT_ENVIRONMENT_WEATHER_REQUEST
0x3809 | S → C | SERVER_AGENT_ENVIRONMENT_WEATHER_UPDATE

### Character selection
Opcode | Direction | Name |
------ | --------- | ---- |
0x7001 | C → S | CLIENT_AGENT_CHARACTER_SELECTION_JOIN_REQUEST
0xB001 | S → C | SERVER_AGENT_CHARACTER_SELECTION_JOIN_RESPONSE
0x7007 | C → S | CLIENT_AGENT_CHARACTER_SELECTION_ACTION_REQUEST
0xB007 | S → C | SERVER_AGENT_CHARACTER_SELECTION_ACTION_RESPONSE
0x7450 | C → S | CLIENT_AGENT_CHARACTER_SELECTION_RENAME_REQUEST
0xB450 | S → C | SERVER_AGENT_CHARACTER_SELECTION_RENAME_RESPONSE

### Accademy
_Still in progress_

Opcode | Direction | Name |
------ | --------- | ---- |
0x7470 | C → S | CLIENT_AGENT_ACCADEMY_CREATE_REQUEST
0xB470 | S → C | SERVER_AGENT_ACCADEMY_CREATE_RESPONSE
0x7471 | C → S | CLIENT_AGENT_ACCADEMY_DISBAND_REQUEST
0xB471 | S → C | SERVER_AGENT_ACCADEMY_DISBAND_RESPONSE
0x7473 | C → S | CLIENT_AGENT_ACCADEMY_KICK_REQUEST
0xB473 | S → C | SERVER_AGENT_ACCADEMY_KICK_RESPONSE
0x7474 | C → S | CLIENT_AGENT_ACCADEMY_LEAVE_REQUEST
0xB474 | S → C | SERVER_AGENT_ACCADEMY_LEAVE_RESPONSE
0x7475 | C → S | CLIENT_AGENT_ACCADEMY_GRADE_REQUEST
0x7477 | C → S | CLIENT_AGENT_ACCADEMY_UPDATE_COMMENT_REQUEST
0xB477 | S → C | SERVER_AGENT_ACCADEMY_UPDATE_COMMENT_RESPONSE
0x747A | C → S | CLIENT_AGENT_ACCADEMY_MATCHING_REGISTRATION_REQUEST
0xB47A | S → C | SERVER_AGENT_ACCADEMY_MATCHING_REGISTRATION_RESPONSE
0x747B | C → S | CLIENT_AGENT_ACCADEMY_MATCHING_CHANGE_REQUEST
0xB47B | S → C | SERVER_AGENT_ACCADEMY_MATCHING_CHANGE_RESPONSE
0x747C | C → S | CLIENT_AGENT_ACCADEMY_MATCHING_DELETE_REQUEST
0xB47C | S → C | SERVER_AGENT_ACCADEMY_MATCHING_DELETE_RESPONSE
0x747D | C → S | CLIENT_AGENT_ACCADEMY_MATCHING_LIST_REQUEST
0xB47D | S → C | SERVER_AGENT_ACCADEMY_MATCHING_LIST_RESPONSE
0x747E | C → S | CLIENT_AGENT_ACCADEMY_MATCHING_JOIN_REQUEST
0x747E | C → S | SERVER_AGENT_ACCADEMY_MATCHING_JOIN_REQUEST
0xB47E | S → C | SERVER_AGENT_ACCADEMY_MATCHING_JOIN_RESPONSE
0x347F | C → S | CLIENT_AGENT_ACCADEMY_MATCHING_JOIN_RESPONSE
0x3C80 | S → C | SERVER_AGENT_ACCADEMY_UPDATE
0x3C81 | S → C | SERVER_AGENT_ACCADEMY_DATA
0x3C82 | S → C | SERVER_AGENT_ACCADEMY_UPDATE_BUFF

### Action
> Work in progress

### Alchemy
_Still in progress_

### CAS
Opcode | Direction | Name |
------ | --------- | ---- |
0x6314 | C → S | CLIENT_AGENT_CAS_ACTION_REQUEST
0xA314 | C → S | SERVER_AGENT_CAS_ACTION_RESPONSE
0x6315 | C → S | SERVER_AGENT_CAS_ACTION_REQUEST
0x6316 | C → S | CLIENT_AGENT_CAS_ACTION_RESPONSE

### Character
_Still in progress_

### Guide
Opcode | Direction | Name |
------ | --------- | ---- |
0x70EA | C → S | CLIENT_AGENT_GUIDE_REQUEST
0xB0EA | S → C | SERVER_AGENT_GUIDE_RESPONSE

### Chat


### Community
Opcode | Direction | Name |
------ | --------- | ---- |
0x7302 | C → S | CLIENT_AGENT_COMMUNITY_FRIEND_ADD_REQUEST
0x7302 | S → C | SERVER_AGENT_COMMUNITY_FRIEND_ADD_REQUEST
0xB302 | S → C | SERVER_AGENT_COMMUNITY_FRIEND_ADD_RESPONSE
0x3303 | C → S | CLIENT_AGENT_COMMUNITY_FRIEND_ADD_RESPONSE
0x7304 | C → S | CLIENT_AGENT_COMMUNITY_FRIEND_DELETE_REQUEST
0xB304 | S → C | SERVER_AGENT_COMMUNITY_FRIEND_DELETE_RESPONSE
0x3305 | S → C | SERVER_AGENT_COMMUNITY_FRIEND_LIST
0x3B07 | S → C | SERVER_AGENT_COMMUNITY_UPDATE
0x7308 | C → S | CLIENT_AGENT_COMMUNITY_MEMO_OPEN_REQUEST
0xB308 | S → C | SERVER_AGENT_COMMUNITY_MEMO_OPEN_RESPONSE
0x7309 | C → S | CLIENT_AGENT_COMMUNITY_MEMO_SEND_REQUEST
0xB309 | S → C | SERVER_AGENT_COMMUNITY_MEMO_SEND_RESPONSE
0x730A | C → S | CLIENT_AGENT_COMMUNITY_MEMO_DELETE_REQUEST
0xB30A | S → C | SERVER_AGENT_COMMUNITY_MEMO_DELETE_RESPONSE
0x730B | C → S | CLIENT_AGENT_COMMUNITY_MEMO_LIST_REQUEST
0xB30B | S → C | SERVER_AGENT_COMMUNITY_MEMO_LIST_RESPONSE
0x730C | C → S | CLIENT_AGENT_COMMUNITY_MEMO_GROUP_SEND_REQUEST
0xB30C | S → C | SERVER_AGENT_COMMUNITY_MEMO_GROUP_SEND_RESPONSE
0x730D | C → S | CLIENT_AGENT_COMMUNITY_BLOCK_UPDATE_REQUEST
0xB30D | S → C | SERVER_AGENT_COMMUNITY_BLOCK_UPDATE_RESPONSE

### Consignment
Opcode | Direction | Name |
------ | --------- | ---- |
0x7506 | C → S | CLIENT_AGENT_CONSIGNMENT_DETAIL_RESPONSE
0xB506 | S → C | SERVER_AGENT_CONSIGNMENT_DETAIL_RESPONSE
0x7507 | C → S | CLIENT_AGENT_CONSIGNMENT_CLOSE_REQUEST
0xB507 | S → C | SERVER_AGENT_CONSIGNMENT_CLOSE_RESPONSE
0x7508 | C → S | CLIENT_AGENT_CONSIGNMENT_REGISTER_REQUEST
0xB508 | S → C | SERVER_AGENT_CONSIGNMENT_REGISTER_RESPONSE
0x7509 | C → S | CLIENT_AGENT_CONSIGNMENT_UNREGISTER_REQUEST
0xB509 | S → C | SERVER_AGENT_CONSIGNMENT_UNREGISTER_RESPONSE
0x750A | C → S | CLIENT_AGENT_CONSIGNMENT_BUY_REQUEST
0xB50A | S → C | SERVER_AGENT_CONSIGNMENT_BUY_RESPONSE
0x750B | C → S | CLIENT_AGENT_CONSIGNMENT_SETTLE_REQUEST
0xB50B | S → C | SERVER_AGENT_CONSIGNMENT_SETTLE_RESPONSE
0x750C | C → S | CLIENT_AGENT_CONSIGNMENT_SEARCH_REQUEST
0xB50C | S → C | SERVER_AGENT_CONSIGNMENT_SEARCH_RESPONSE
0x750E | C → S | CLIENT_AGENT_CONSIGNMENT_LIST_REQUEST
0xB50E | S → C | SERVER_AGENT_CONSIGNMENT_LIST_RESPONSE
0x350D | S → C | SERVER_AGENT_CONSIGNMENT_UPDATE

### COS (Call of summons)
_Still in progress_

Opcode | Direction | Name |
------ | --------- | ---- |
0x70C5 | C → S | CLIENT_AGENT_COS_COMMAND
0x70C6 | C → S | CLIENT_AGENT_COS_TERMINATION_REQUEST
0xB0C6 | S → C | SERVER_AGENT_COS_TERMINATION_RESPONSE
0x30C8 | S → C | SERVER_AGENT_COS_DATA
0x30C9 | S → C | SERVER_AGENT_COS_UPDATE
0x70CB | C → S | CLIENT_AGENT_COS_UPDATE_MOUNTSTATE_REQUEST
0xB0CB | S → C | SERVER_AGENT_COS_UPDATE_MOUNTSTATE_RESPONSE
0x7117 | C → S | CLIENT_AGENT_COS_NAMING_REQUEST
0x7117 | C → S | CLIENT_AGENT_COS_UNSUMMON_REQUEST
0x7420 | C → S | CLIENT_AGENT_COS_UPDATE_SETTNGS_REQUEST
0xB420 | S → C | SERVER_AGENT_COS_UPDATE_SETTINGS_RESPONSE

### Entity
_Still in progress_

### Exchange
Opcode | Direction | Name |
------ | --------- | ---- |
0x7081 | C → S | CLIENT_AGENT_EXCHANGE_START_REQUEST
0xB081 | S → C | SERVER_AGENT_EXCHANGE_START_RESPONSE
0x7082 | C → S | CLIENT_AGENT_EXCHANGE_CONFIRM_REQUEST
0xB082 | S → C | SERVER_AGENT_EXCHANGE_CONFIRM_RESPONSE
0x7083 | C → S | CLIENT_AGENT_EXCHANGE_APPROVE_REQUEST
0xB083 | S → C | SERVER_AGENT_EXCHANGE_APPROVE_RESPONSE
0x7084 | C → S | CLIENT_AGENT_EXCHANGE_CANCEL_REQUEST
0xB084 | S → C | SERVER_AGENT_EXCHANGE_CANCEL_RESPONSE
0x3085 | S → C | SERVER_AGENT_EXCHANGE_STARTED
0x3086 | S → C | SERVER_AGENT_EXCHANGE_CONFIRMED
0x3087 | S → C | SERVER_AGENT_EXCHANGE_APPROVED
0x3088 | S → C | SERVER_AGENT_EXCHANGE_CANCELED
0x3089 | S → C | SERVER_AGENT_EXCHANGE_UPDATE_GOLD
0x308C | S → C | SERVER_AGENT_EXCHANGE_UPDATE_ITEMS

### FGW (Forgotten World)
_Still in progress_

Opcode | Direction | Name |
------ | --------- | ---- |
0x7519 | S → C | CLIENT_AGENT_FGW_RECALL_LIST_REQUEST
0xB519 | S → C | SERVER_AGENT_FGW_RECALL_LIST_RESPONSE
0x751A | S → C | CLIENT_AGENT_FGW_RECALL_MEMBER_REQUEST
0x751A | S → C | SERVER_AGENT_FGW_RECALL_MEMBER_REQUEST
0x751C | S → C | CLIENT_AGENT_FGW_RECALL_MEMBER_RESPONSE
0xB51C | S → C | SERVER_AGENT_FGW_RECALL_MEMBER_RESPONSE
0x751D | S → C | CLIENT_AGENT_FGW_EXIT_REQUEST
0xB51D | S → C | SERVER_AGENT_FGW_EXIT_RESPONSE
0x351E | S → C | SERVER_AGENT_ENTITY_EVENZONE_SWITCH

### Guild

### Fortress
_Still in progress_

### Hotkeys
_Still in progress_

### Inventory
_Still in progress_

### Operator
Opcode | Direction | Name |
------ | --------- | ---- |
0x7010 | C → S | CLIENT_AGENT_OPERATOR_REQUEST
0xB010 | S → C | SERVER_AGENT_OPERATOR_RESPONSE

### Party 
Opcode | Direction | Name |
------ | --------- | ---- |
0x7060 | C → S | CLIENT_AGENT_PARTY_CREATE_REQUEST
0x7061 | C → S | CLIENT_AGENT_PARTY_LEAVE
0x7062 | C → S | CLIENT_AGENT_PARTY_INVITE_REQUEST
0xB062 | S → C | SERVER_AGENT_PARTY_INVITE_RESPONSE
0x7063 | C → S | CLIENT_AGENT_PARTY_BANISH
0x3065 | S → C | SERVER_AGENT_PARTY_CREATE_FROM_MATCHING
0x3068 | S → C | SERVER_AGENT_PARTY_DISTRIBUTION
0x7069 | C → S | CLIENT_AGENT_PARTY_MATCHING_FORM_REQUEST
0xB069 | S → C | SERVER_AGENT_PARTY_MATCHING_FORM_RESPONSE
0x706A | C → S | CLIENT_AGENT_PARTY_MATCHING_CHANGE_REQUEST
0xB06A | S → C | SERVER_AGENT_PARTY_MATCHING_CHANGE_RESPONSE
0x706B | C → S | CLIENT_AGENT_PARTY_MATCHING_DELETE_REQUEST
0xB06B | S → C | SERVER_AGENT_PARTY_MATCHING_DELETE_RESPONSE
0x706C | C → S | CLIENT_AGENT_PARTY_MATCHING_LIST_REQUEST
0xB06C | S → C | SERVER_AGENT_PARTY_MATCHING_LIST_RESPONSE
0x706D | C → S | CLIENT_AGENT_PARTY_MATCHING_JOIN_REQUEST
0x706D | S → C | SERVER_AGENT_PARTY_MATCHING_JOIN_REQUEST
0xB06D | S → C | SERVER_AGENT_PARTY_MATCHING_JOIN_RESPONSE
0x306E | C → S | CLIENT_AGENT_PARTY_MATCHING_JOIN_RESPONSE
0x3864 | S → C | SERVER_AGENT_PARTY_UPDATE
0x3865 | S → C | SERVER_AGENT_PARTY_CREATE

### Quest
_Still in progress_

### Silk
_Still in progress_

Opcode | Direction | Name |
------ | --------- | ---- |
0x711A | C → S | CLIENT_AGENT_SILK_HISTORY_REQUEST
0xB11A | S → C | SERVER_AGENT_SILK_HISTORY_RESPONSE
0x3153 | S → C | SERVER_AGENT_SILK_UPDATE

### Skill 
Opcode | Direction | Name |
------ | --------- | ---- |
0x70A1 | C → S | CLIENT_AGENT_SKILL_LEARN_REQUEST
0xB0A1 | S → C | SERVER_AGENT_SKILL_LEARN_RESPONSE
0x70A2 | C → S | CLIENT_AGENT_SKILL_MASTERY_LEARN_REQUEST
0xB0A2 | S → C | SERVER_AGENT_SKILL_MASTERY_LEARN_RESPONSE
0x7202 | C → S | CLIENT_AGENT_SKILL_WITHDRAW_REQUEST
0xB202 | S → C | SERVER_AGENT_SKILL_WITHDRAW_RESPONSE
0x7203 | C → S | CLIENT_AGENT_SKILL_MASTERY_WITHDRAW_REQUEST
0xB203 | S → C | SERVER_AGENT_SKILL_MASTERY_WITHDRAW_RESPONSE

### Stall
Opcode | Direction | Name |
------ | --------- | ---- |
0x70B1 | C → S | CLIENT_AGENT_STALL_CREATE_REQUEST
0xB0B1 | S → C | SERVER_AGENT_STALL_CREATE_RESPONSE
0x70B2 | C → S | CLIENT_AGENT_STALL_DESTROY_REQUEST
0xB0B2 | S → C | SERVER_AGENT_STALL_DESTROY_RESPONSE
0x70B3 | C → S | CLIENT_AGENT_STALL_TALK_REQUEST
0xB0B3 | S → C | SERVER_AGENT_STALL_TALK_RESPONSE
0x70B4 | C → S | CLIENT_AGENT_STALL_BUY_REQUEST
0xB0B4 | S → C | SERVER_AGENT_STALL_BUY_RESPONSE
0x70B5 | C → S | CLIENT_AGENT_STALL_LEAVE_REQUEST
0xB0B5 | S → C | SERVER_AGENT_STALL_LEAVE_RESPONSE
0x30B7 | S → C | SERVER_AGENT_ENTITY_STALL_ACTION
0x30B8 | S → C | SERVER_AGENT_ENTITY_STALL_CREATE
0x30B9 | S → C | SERVER_AGENT_ENTITY_STALL_DESTROY
0x70BA | C → S | CLIENT_AGENT_STALL_UPDATE_REQUEST
0xB0BA | S → C | SERVER_AGENT_STALL_UPDATE_RESPONSE
0x30BB | S → C | SERVER_AGENT_ENTITY_UPDATE_STALL_NAME