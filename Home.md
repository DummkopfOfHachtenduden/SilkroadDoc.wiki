# Silkroad Developer Wiki
This wiki is designed to provide information to developers regarding file *formats* and *packets* used in Silkroad Online.
All *formats* and *packets* are based on vSRO 1.88.

# Table of content
- 1.0 - [[Formats|Home#formats]]
   - 1.1 - [[Format relations|Home#Format-relations]]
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
0x5000 | S -> C | SERVER_GLOBAL_HANDSHAKE_SETUP_CHALLENGE
0x5000 | C -> S | CLIENT_GLOBAL_HANDSHAKE_RESPONSE
0x9000 | C -> S | CLIENT_GLOBAL_HANDSHAKE_ACCEPT
0x2001 | S -> C | SERVER_GLOBAL_MODULE_IDENTIFICATION
0x2001 | C -> S | CLIENT_GLOBAL_MODULE_IDENTIFICATION
0x2002 | C -> S | CLIENT_GLOBAL_MODULE_KEEP_ALIVE
0x600D | Both   | CROSS_GLOBAL_MASSIVE_MESSAGE

![Global packet flow](http://i.imgur.com/qV6nLtd.png?1)

## Gateway packets
Packets used when communicating with GatewayServer

### Patch
 Opcode | Direction | Name |
------ | --------- | ---- |
0x6100 | C -> S | CLIENT_GATEWAY_PATCH_REQUEST
0xA100 | S -> C | SERVER_GATEWAY_PATCH_RESPONSE

### Notice (News)
Opcode | Direction | Name |
------ | --------- | ---- |
0x6104 | C -> S | CLIENT_GATEWAY_NOTICE_REQUEST
0xA104 | S -> C | SERVER_GATEWAY_NOTICE_RESPONSE

### Shards (Server list)
Opcode | Direction | Name |
------ | --------- | ---- |
0x6106 | C -> S | CLIENT_GATEWAY_SHARD_LIST_PING_REQUEST
0xA106 | S -> C | SERVER_GATEWAY_SHARD_LIST_PING_RESPONSE
0x6101 | C -> S | CLIENT_GATEWAY_SHARD_LIST_REQUEST
0xA101 | S -> C | SERVER_GATEWAY_SHARD_LIST_RESPONSE

### Login
Opcode | Direction | Name |
------ | --------- | ---- |
0x6102 | C -> S | CLIENT_GATEWAY_LOGIN_REQUEST
0x2322 | S -> C | SERVER_GATEWAY_LOGIN_IBUV_CHALLENGE
0x6323 | C -> S | CLIENT_GATEWAY_LOGIN_IBUV_CONFIRM_REQUEST
0xA323 | S -> C | SERVER_GATEWAY_LOGIN_IBUV_CONFIRM_RESPONSE
0xA102 | S -> C | SERVER_GATEWAY_LOGIN_RESPONSE

![GatewayServerFlow](http://i.imgur.com/LJ8gtog.png)
## Download packets
Packets used when communicating with DownloadServer

Opcode | Direction | Name |
------ | --------- | ---- |
0x6004 | C -> S | CLIENT_DOWNLOAD_FILE_REQUEST
0x1001 | S -> C | CLIENT_DOWNLOAD_FILE_DATA_CHUNK
0xA004 | C -> S | CLIENT_DOWNLOAD_FILE_COMPLETE

![DownloadServer_PacketFlow](http://i.imgur.com/quEGBew.png)

## Agent packets
Packets used when communicating with AgentServer (dispatched to GameServer)

### Authentication
Opcode | Direction | Name |
------ | --------- | ---- |
0x6103 | C -> S | CLIENT_AGENT_AUTH_REQUEST
0xA103 | S -> C | SERVER_AGENT_AUTH_RESPONSE

### Logout
Opcode | Direction | Name |
------ | --------- | ---- |
0x7005 | C -> S | CLIENT_AGENT_LOGOUT_REQUEST
0xB005 | S -> C | SERVER_AGENT_LOGOUT_RESPONSE
0x7006 | C -> S | CLIENT_AGENT_LOGOUT_CANCEL_REQUEST
0xB006 | S -> C | SERVER_AGENT_LOGOUT_CANCEL_RESPONSE
0x300A | S -> C | SERVER_AGENT_LOGOUT_SUCESS

### Environment
Opcode | Direction | Name |
------ | --------- | ---- |
0x3020 | S -> C | SERVER_AGENT_ENVIRONMENT_CELESTIAL_POSITION
0x3027 | S -> C | SERVER_AGENT_ENVIRONMENT_CELESTIAL_UPDATE
0x750E | C -> S | CLIENT_AGENT_ENVIRONMENT_WEATHER_REQUEST
0x3809 | S -> C | SERVER_AGENT_ENVIRONMENT_WEATHER_UPDATE

### Accademy

### Action

### Alchemy

### CAS

### Character

### Character selection

### Guide

### Chat

### Community

### Consignment

### COS (Call of summons)

### Entity

### Exchange

### FGW (Forgotten World)

### Guild

### Fortress

### Hotkeys

### Inventory

### Operator

### Party 

### Quest

### Cash

### Skill 
Opcode | Direction | Name |
------ | --------- | ---- |
0x70A1 | C -> S | CLIENT_AGENT_SKILL_LEARN_REQUEST
0xB0A1 | S -> C | SERVER_AGENT_SKILL_LEARN_RESPONSE
0x70A2 | C -> S | CLIENT_AGENT_SKILL_MASTERY_LEARN_REQUEST
0xB0A2 | S -> C | SERVER_AGENT_SKILL_MASTERY_LEARN_RESPONSE
0x7202 | C -> S | CLIENT_AGENT_SKILL_WITHDRAW_REQUEST
0xB202 | S -> C | SERVER_AGENT_SKILL_WITHDRAW_RESPONSE
0x7203 | C -> S | CLIENT_AGENT_SKILL_MASTERY_WITHDRAW_REQUEST
0xB203 | S -> C | SERVER_AGENT_SKILL_MASTERY_WITHDRAW_RESPONSE

### Stall