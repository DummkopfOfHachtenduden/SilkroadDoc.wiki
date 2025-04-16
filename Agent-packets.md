Packets used when communicating with AgentServer (dispatched to ShardManager or GameServer)

### Academy

* [[AcademyUpdateType]]
* [[AcademyMemberInfoType]]
* [[AcademyMemberClass]]
* [[AcademyMemberDeleteReason]]
* [[AcademyErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7470 | 0xB470 | [[AGENT_ACADEMY_CREATE]]
0x7471 | 0xB471 | [[AGENT_ACADEMY_DISBAND]]
0x7472 | 0xB472 | sro_client.008997A0
0x7473 | 0xB473 | [[AGENT_ACADEMY_KICK]]
0x7474 | 0xB474 | [[AGENT_ACADEMY_LEAVE]]
0x7475 | 0xB475 | [[AGENT_ACADEMY_GRADE]]
0x7476 | 0xB476 | sro_client.008998F0
0x7477 | 0xB477 | [[AGENT_ACADEMY_UPDATE_COMMENT]]
0x7478 | 0xB478 | [[AGENT_ACADEMY_HONOR_RANK]]
0x747A | 0xB47A | [[AGENT_ACADEMY_MATCHING_REGISTER]]
0x747B | 0xB47B | [[AGENT_ACADEMY_MATCHING_CHANGE]]
0x747C | 0xB47C | [[AGENT_ACADEMY_MATCHING_DELETE]]
0x747D | 0xB47D | [[AGENT_ACADEMY_MATCHING_LIST]]
0x747E | 0xB47E | [[AGENT_ACADEMY_MATCHING_JOIN]]
None | 0x747E | [[AGENT_ACADEMY_MATCHING_REQUEST]]
0x347F | None | [[AGENT_ACADEMY_MATCHING_RESPONSE]]
0x7483 | 0xB483 | sro_client.0089B7B0
None | 0x3C80 | [[AGENT_ACADEMY_UPDATE]]
None | 0x3C81 | [[AGENT_ACADEMY_INFO]]
None | 0x3C82 | [[AGENT_ACADEMY_UPDATE_BUFF]]
None | 0x3C86 | sro_client.0089BF00
None | 0x3C87 | sro_client.0089BAE0

***

### Action
_Work in progress_

***

### Alchemy

* [[AlchemyAction]]
* [[AlchemyType]]
* [[AlchemyErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7150 | 0xB150 | [[AGENT_ALCHEMY_REINFORCE]]
0x7151 | 0xB151 | [[AGENT_ALCHEMY_ENCHANT]]
0x7155 | 0xB155 | [[AGENT_ALCHEMY_MANUFACTURE]]
None | 0x3156 | [[AGENT_ALCHEMY_CANCELED]]
0x7157 | 0xB157 | [[AGENT_ALCHEMY_DISMANTLE]]
0x716A | 0xB16A | [[AGENT_ALCHEMY_SOCKET]]

***

### Authentication

* [[AuthenticationErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x6103 | 0xA103 | [[AGENT_AUTH]]

***

### Battle Arena

* [[BArenaGameResult]]
* [[BArenaGameType]]
* [[BArenaGameTypeMask]]
* [[BArenaMatchType]]
* [[BArenaOperation]]
* [[BArenaRequestType]]
* [[BArenaTeam]]
* [[BArenaUpdate]]
* [[BArenaGameResult]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
None | 0x34D2 | [[AGENT_BARENA_OPERATION]]
0x74D3 | None | [[AGENT_BARENA_REQUEST]]

***

### CAS (Customer Advisory Service)

* [[CASCategory]]
* [[CASClientAction]]
* [[CASServerAction]]
* [[CASErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x6314 | 0xA314 | [[AGENT_CAS_CLIENT]]
None | 0x6315 | [[AGENT_CAS_SERVER_REQUEST]]
0x6316 | None | [[AGENT_CAS_SERVER_RESPONSE]]

***

### Character

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x70A7 | None | [[AGENT_CHARACTER_BODYSTATE_REQUEST]]
None | 0x304E | [[AGENT_CHARACTER_INFO_UPDATE]]
None | 0x3056 | [[AGENT_CHARACTER_EXP_UPDATE]]


***

### Character selection

* [[CharacterSelectionAction]]
* [[CharacterSelectionErrorCode]]
* [[CharacterSelectionMemberClass]]
* [[CharacterSelectionRenameAction]]
* [[CharacterSelectionRenameErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7001 | 0xB001 | [[AGENT_CHARACTER_SELECTION_JOIN]]
0x7007 | 0xB007 | [[AGENT_CHARACTER_SELECTION_ACTION]]
0x7450 | 0xB450 | [[AGENT_CHARACTER_SELECTION_RENAME]]

***

### Chat

* [[ChatType]]
* [[ChatErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7025 | 0xB025 | [[AGENT_CHAT]]
None | 0x3026 | [[AGENT_CHAT_UPDATE]]
None | 0x302D | [[AGENT_CHAT_RESTRICT]]

***

### Community

* [[FriendErrorCode]]
* [[MemoTargetType]]
* [[MemoErrorCode]]
* [[BlockUpdateType]]
* [[BlockUpdateResult]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7302 | 0xB302 | [[AGENT_COMMUNITY_FRIEND_ADD]]
None | 0x7302 | [[AGENT_COMMUNITY_FRIEND_REQUEST]]
0x3303 | None | [[AGENT_COMMUNITY_FRIEND_RESPONSE]]
0x7304 | 0xB304 | [[AGENT_COMMUNITY_FRIEND_DELETE]]
None | 0x3305 | [[AGENT_COMMUNITY_FRIEND_INFO]]
0x7308 | 0xB308 | [[AGENT_COMMUNITY_MEMO_OPEN]]
0x7309 | 0xB309 | [[AGENT_COMMUNITY_MEMO_SEND]]
0x730A | 0xB30A | [[AGENT_COMMUNITY_MEMO_DELETE]]
0x730B | 0xB30B | [[AGENT_COMMUNITY_MEMO_LIST]]
0x730C | 0xB30C | [[AGENT_COMMUNITY_MEMO_SEND_GROUP]]
0x730D | 0xB30D | [[AGENT_COMMUNITY_BLOCK]]

***

### Config

* [[ConfigType]]
* [[ConfigSlotContentType]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7158 | None | [[AGENT_CONFIG_UPDATE]]

***

### Consignment

* [[ConsignmentDetailType]]
* [[ConsignmentSaleStatus]]
* [[ConsignmentSearchType]]
* [[ConsignmentErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7506 | 0xB506 | [[AGENT_CONSIGNMENT_DETAIL]]
0x7507 | 0xB507 | [[AGENT_CONSIGNMENT_CLOSE]]
0x7508 | 0xB508 | [[AGENT_CONSIGNMENT_REGISTER]]
0x7509 | 0xB509 | [[AGENT_CONSIGNMENT_UNREGISTER]]
0x750A | 0xB50A | [[AGENT_CONSIGNMENT_BUY]]
0x750B | 0xB50B | [[AGENT_CONSIGNMENT_SETTLE]]
0x750C | 0xB50C | [[AGENT_CONSIGNMENT_SEARCH]]
None | 0x350D | [[AGENT_CONSIGNMENT_UPDATE]]
0x750E | 0xB50E | [[AGENT_CONSIGNMENT_LIST]]
None | 0x3530 | [[AGENT_CONSIGNMENT_BUFF_ADD]]
None | 0x3531 | [[AGENT_CONSIGNMENT_BUFF_REMOVE]]
None | 0x3532 | [[AGENT_CONSIGNMENT_BUFF_UPDATE]]

*** 

### COS (Call On Summons)

* [[COSCommand]]
* [[COSMoveType]]
* [[COSSettings]]
* [[COSUpdate]]
* [[COSUpdateState]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x70C5 | 0xB0C5 | [[AGENT_COS_COMMAND]]
0x70C6 | 0xB0C6 | [[AGENT_COS_TERMINATE]]
0x70C7 | 0xB0C7 | sro_client.008A7AC0
None | 0x30C8 | [[AGENT_COS_INFO]]
None | 0x30C9 | [[AGENT_COS_UPDATE]]
None | 0x30CA | [[AGENT_COS_UPDATE_STATE]]
0x70CB | 0xB0CB | [[AGENT_COS_UPDATE_RIDESTATE]]
0x7116 | 0xB116 | [[AGENT_COS_UNSUMMON]]
0x7117 | 0xB117 | [[AGENT_COS_NAME]]
0x7420 | 0xB420 | [[AGENT_COS_UPDATE_SETTINGS]]

***

### Entity

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7021 | 0xB021 | [[AGENT_ENTITY_MOVEMENT]]
None | 0xB070 | [[AGENT_ENTITY_SKILL_CAST_BEGIN]]
None | 0xB071 | [[AGENT_ENTITY_SKILL_CAST_END]]
None | 0xB0BD | [[AGENT_ENTITY_SKILL_BUFF_ADD]]
None | 0xB072 | [[AGENT_ENTITY_SKILL_BUFF_REMOVE]]
None | 0x30BF | [[AGENT_ENTITY_STATE_UPDATE]]

***

### Environment

* [[WeatherType]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
None | 0x3020 | [[AGENT_ENVIRONMENT_CELESTIAL_POSITION]]
None | 0x3027 | [[AGENT_ENVIRONMENT_CELESTIAL_UPDATE]]
None | 0x3809 | [[AGENT_ENVIRONMENT_WEATHER_UPDATE]]

***

### Exchange

* [[ExchangeUpdateType]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7081 | 0xB081 | [[AGENT_EXCHANGE_START]]
0x7082 | 0xB082 | [[AGENT_EXCHANGE_CONFIRM]]
0x7083 | 0xB083 | [[AGENT_EXCHANGE_APPROVE]]
0x7084 | 0xB084 | [[AGENT_EXCHANGE_CANCEL]]
None | 0x3085 | [[AGENT_EXCHANGE_STARTED]]
None | 0x3086 | [[AGENT_EXCHANGE_CONFIRMED]]
None | 0x3087 | [[AGENT_EXCHANGE_APPROVED]]
None | 0x3088 | [[AGENT_EXCHANGE_CANCELED]]
None | 0x3089 | [[AGENT_EXCHANGE_UPDATE]]
None | 0x308C | [[AGENT_EXCHANGE_UPDATE_ITEMS]]

***

### FGW (Forgotten World)

* [[FGWRecallEligibility]]
* [[FGWErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7519 | 0xB519 | [[AGENT_FGW_RECALL_LIST]]
0x751A | 0xB51A | [[AGENT_FGW_RECALL_MEMBER]]
None | 0x741A | [[AGENT_FGW_RECALL_REQUEST]]
0x751C | 0xB51C | [[AGENT_FGW_RECALL_RESPONSE]]
0x751D | 0xB51D | [[AGENT_FGW_EXIT]]
None | 0x351E | [[AGENT_FGW_UPDATE]]

***

### FlagWar (Capture the Flag)

* [[FlagWarUpdateType]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
None | 0x34B1 | [[AGENT_FLAGWAR_UPDATE]]
0x74B2 | None | [[AGENT_FLAGWAR_REGISTER]]

***

### FRPVP (Free PVP)

* [[FRPVPMode]]
* [[FRPVPErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7516 | 0xB516 | [[AGENT_FRPVP_UPDATE]]

***

#### Game

* [[NoticeType]]
* [[RequestType]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
None | 0x300C | [[AGENT_GAME_NOTIFY]]
0x3012 | None | [[AGENT_GAME_READY]]
0x3014 | None | [[AGENT_GAME_READY]]
0x3080 | 0x3080 | [[AGENT_GAME_INVITE]]
None | 0x35B5 | [[AGENT_GAME_RESET]]
0x35B6 | - | [[AGENT_GAME_RESET_COMPLETE]]
None | 0x34BE | [[AGENT_GAME_SERVERTIME]]

***

### Guide

* [[GuideFlag]]
* [[GuideErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x70EA | 0xB0EA | [[AGENT_GUIDE]]

***

### Guild

* [[CrestUpdateType]]
* [[GuildErrorCode]]
* [[GuildGPHistoryReason]]
* [[GuildInfoType]]
* [[GuildMecenaryAttr]]
* [[GuildMemberClass]]
* [[GuildMemberInfoFlag]]
* [[GuildPermissionsFlags]]
* [[GuildUpdateType]]
* [[GuildWarScoring]]
* [[UnionInfoType]]
* [[UnionMemberInfoType]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
None | 0x30EF | [[AGENT_GUILD_ENTITY_UPDATE_HOSTILITY]]
0x70F0 | 0xB0F0 | [[AGENT_GUILD_CREATE]]
0x70F1 | 0xB0F1 | [[AGENT_GUILD_DISBAND]]
0x70F2 | 0xB0F2 | [[AGENT_GUILD_LEAVE]]
0x70F3 | 0xB0F3 | [[AGENT_GUILD_INVITE]]
0x70F4 | 0xB0F4 | [[AGENT_GUILD_KICK]]
None | 0x38F5 | [[AGENT_GUILD_UPDATE]]
~~0x70F6~~ | ~~0xB0F6~~ | ~~[[AGENT_GUILD_DONATE_OBSOLETE]]~~
None | 0xB0F8 | sro_client.00881890
0x70F9 | 0xB0F9 | [[AGENT_GUILD_UPDATE_NOTICE]]
0x70FA | 0xB0FA | [[AGENT_GUILD_PROMOTE]]
0x70FB | 0xB0FB | [[AGENT_GUILD_UNION_INVITE]]
0x70FC | 0xB0FC | [[AGENT_GUILD_UNION_LEAVE]]
0x70FD | 0xB0FD | [[AGENT_GUILD_UNION_KICK]]
0x70FF | 0xB0FF | [[AGENT_GUILD_UPDATE_SIEGEAUTH]]
None | 0x30FF | [[AGENT_GUILD_ENTITY_UPDATE]]
None | 0x3100 | [[AGENT_GUILD_ENTITY_REMOVE]]
None | 0x34B3 | [[AGENT_GUILD_INFO_BEGIN]]
None | 0x3101 | [[AGENT_GUILD_INFO_DATA]]
None | 0x34B4 | [[AGENT_GUILD_INFO_END]]
None | 0x3102 | [[AGENT_GUILD_UNION_INFO]]
None | 0x3103 | [[AGENT_GUILD_ENTITY_UPDATE_SIEGEAUTH]]
0x7103 | 0xB103 | [[AGENT_GUILD_TRANSFER]]
0x7104 | 0xB104 | [[AGENT_GUILD_UPDATE_PERMISSION]]
0x7105 | 0xB105 | [[AGENT_GUILD_ELECTION_START]]
0x7106 | 0xB106 | [[AGENT_GUILD_ELECTION_PARTICIPATE]]
0x7107 | 0xB107 | [[AGENT_GUILD_ELECTION_VOTE]]
None | 0x3908 | [[AGENT_GUILD_ELECTION_UPDATE]]
None | 0x3109 | [[AGENT_GUILD_WAR_INFO]]
0x7110 | 0xB110 | [[AGENT_GUILD_WAR_START]]
None | 0x7110 | [[AGENT_GUILD_WAR_REQUEST]]
0x7112 | 0xB112 | [[AGENT_GUILD_WAR_END]]
0x7113 | 0xB113 | sro_client.00881F80
0x7114 | 0xB114 | [[AGENT_GUILD_WAR_REWARD]]
0x7250 | 0xB250 | [[AGENT_GUILD_STORAGE_OPEN]]
0x7251 | 0xB251 | [[AGENT_GUILD_STORAGE_CLOSE]]
0x7252 | 0xB252 | [[AGENT_GUILD_STORAGE_LIST]]
None | 0x3253 | [[AGENT_GUILD_STORAGE_BEGIN]]
None | 0x3254 | [[AGENT_GUILD_STORAGE_END]]
None | 0x3255 | [[AGENT_GUILD_STORAGE_DATA]]
0x7256 | 0xB256 | [[AGENT_GUILD_UPDATE_NICKNAME]]
None | 0x3256 | [[AGENT_GUILD_ENTITY_UPDATE_NICKNAME]]
None | 0x3257 | [[AGENT_GUILD_ENTITY_UPDATE_CREST]]
0x7258 | 0x7258 | [[AGENT_GUILD_DONATE]]
0x7259 | 0x7259 | [[AGENT_GUILD_MERCENARY_ATTR]]
0x725A | 0x725A | [[AGENT_GUILD_MERCENARY_TERMINATE]]
0x7501 | 0xB501 | [[AGENT_GUILD_GP_HISTORY]]

*** 

### Inventory

* [[BindingOptionType]]
* [[EquipmentSlot]]
* [[InventoryErrorCode]]
* [[InventoryOperation]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
None | 0x3038 | [[AGENT_INVENTORY_ENTITY_EQUIP]]
None | 0x3039 | [[AGENT_INVENTORY_ENTITY_UNEQUIP]]
None | 0x3040 | [[AGENT_INVENTORY_UPDATE_ITEM_STATS]]
None | 0x3041 | [[AGENT_INVENTORY_ENTITY_EQUIP_TIMER_START]]
None | 0x3042 | [[AGENT_INVENTORY_ENTITY_EQUIP_TIMER_STOP]]
None | 0x3047 | [[AGENT_INVENTORY_STORAGE_INFO_BEGIN]]
None | 0x3048 | [[AGENT_INVENTORY_STORAGE_INFO_END]]
None | 0x3049 | [[AGENT_INVENTORY_STORAGE_INFO_DATA]]
None | 0x3052 | [[AGENT_INVENTORY_UPDATE_ITEM_DURABILITY]]
None | 0x3092 | [[AGENT_INVENTORY_UPDATE_SIZE]]
None | 0x3201 | [[AGENT_INVENTORY_UPDATE_AMMO]]
0x7034 | 0xB034 | [[AGENT_INVENTORY_OPERATION]]
0x703C | 0xB03C | [[AGENT_INVENTORY_STORAGE_OPEN]]
0x703E | 0xB03E | [[AGENT_INVENTORY_ITEM_REPAIR]]
0x703F | 0xB03F | sro_client.00880A70
0x704C | 0xB04C | [[AGENT_INVENTORY_ITEM_USE]]

***

### Job

* [[JobState]]
* [[JobRankType]]
* [[JobErrorCode]]
* [[JobSafeTradeErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
None | 0x30E0 | [[AGENT_JOB_UPDATE_PRICE]]
0x70E1 | 0xB0E1 | [[AGENT_JOB_JOIN]]
0x70E2 | 0xB0E2 | [[AGENT_JOB_LEAVE]]
0x70E3 | 0xB0E3 | [[AGENT_JOB_ALIAS]]
0x70E4 | 0xB0E4 | [[AGENT_JOB_RANKING]]
0x70E5 | 0xB0E5 | [[AGENT_JOB_OUTCOME]]
0x70E6 | 0xB0E6 | [[AGENT_JOB_PREV_INFO]]
None | 0x30E6 | [[AGENT_JOB_UPDATE_EXP]]
None | 0x30E7 | [[AGENT_JOB_COS_DISTANCE]]
None | 0x30E8 | [[AGENT_JOB_UPDATE_SCALE]]
0x74D4 | 0xB4D4 | [[AGENT_JOB_EXPORT_DETAIL]]
None | 0x34D5 | [[AGENT_JOB_UPDATE_SAFETRADE]]

***

### Logout

* [[LogoutMode]]
* [[LogoutErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7005 | 0xB005 | [[AGENT_LOGOUT]]
0x7006 | 0xB006 | [[AGENT_LOGOUT_CANCEL]]
None | 0x300A | [[AGENT_LOGUT_SUCCESS]]

***

### MagicOption

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x34A9 | 0x34AA | [[AGENT_MAGICOPTION_GRANT]]

***

### Operator

* [[OperatorCommand]]
* [[OperatorBlockType]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
None | 0x3405 | [[AGENT_OPERATOR_PUNISHMENT]]
0x7010 | 0xB010 | [[AGENT_OPERATOR_COMMAND]]

***

### Party
* [[PartyInfoFlag]]
* [[PartyLeaveType]]
* [[PartyMatchingJoinResult]]
* [[PartyUpdateType]]
* [[PartyMemberInfoFlag]]
* [[PartyPurpose]]
* [[PartySettingsFlag]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7060 | 0xB060 | [[AGENT_PARTY_CREATE]]
0x7061 | ~~0xB061~~ | [[AGENT_PARTY_LEAVE]]
0x7062 | 0xB062 | [[AGENT_PARTY_INVITE]]
0x7063 | ~~0xB063~~ | [[AGENT_PARTY_KICK]]
None | 0x3864 | [[AGENT_PARTY_UPDATE]]
None | 0x3865 | [[AGENT_PARTY_CREATED]]
None | 0x3065 | [[AGENT_PARTY_CREATED_FROM_MATCHING]]
None | 0xB067 | sro_client.OnJoinPartyAck
None | 0x3068 | [[AGENT_PARTY_DISTRIBUTION]]
0x7069 | 0xB069 | [[AGENT_PARTY_MATCHING_FORM]]
0x706A | 0xB06A | [[AGENT_PARTY_MATCHING_CHANGE]]
0x706B | 0xB06B | [[AGENT_PARTY_MATCHING_DELETE]]
0x706C | 0xB06C | [[AGENT_PARTY_MATCHING_LIST]]
0x706D | 0xB06D | [[AGENT_PARTY_MATCHING_JOIN]]
0x306E | 0x706D | [[AGENT_PARTY_MATCHING_PLAYER_JOIN]]

*** 

### PK

C → S  | S → C  | Name |
:-----:|:------:| ---- |
None | 0x30CD | [[AGENT_PK_UPDATE_PENALTY]]
None | 0x30CE | [[AGENT_PK_UPDATE_DAILY]]
None | 0x30D3 | [[AGENT_PK_UPDATE_LEVEL]]

***

### Quest

* [[QuestType]]
* [[QuestUpdateType]]
* [[QuestMark]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x30D4 | 0x30D4 | [[AGENT_QUEST_TALK]]
None | 0x30D5 | [[AGENT_QUEST_UPDATE]]
None | 0x30D6 | [[AGENT_QUEST_MARK_ADD]]
None | 0x30D7 | [[AGENT_QUEST_MARK_REMOVE]]
0x70D8 | 0xB0D8 | [[AGENT_QUEST_DINGDONG]]
0x70D9 | 0xB0D9 | [[AGENT_QUEST_ABANDON]]
None | 0x30DA | [[AGENT_QUEST_GATHER]]
0x70DB | 0xB0DB | [[AGENT_QUEST_GATHER_CANCEL]]
None | 0x30DC | [[AGENT_QUEST_CAPTURE_RESULT]]
None | 0x30EC | [[AGENT_QUEST_NOTIFY]]
None | 0x3514 | [[AGENT_QUEST_REWARD_TALK]]
0x7515 | 0x3515 | [[AGENT_QUEST_REWAD_SELECT]]
None | 0x3CA2 | [[AGENT_QUEST_SCRIPT]]

### Siege

* [[SiegeAction]]
* [[SiegeAuthorityFlag]]
* [[SiegeErrorCode]]
* [[SiegeNPC]]
* [[SiegePeriod]]
* [[SiegeRequestType]]
* [[SiegeReturnErrorCode]]
* [[SiegeScheduleDayOfWeek]]
* [[SiegeStructState]]
* [[SiegeStructUpgradeIndex]]
* [[SiegeUpdateType]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x705D | 0xB05D | [[AGENT_SIEGE_RETURN]]
0x705E | 0xB05E | [[AGENT_SIEGE_ACTION]]
None | 0x385F | [[AGENT_SIEGE_UPDATE]]

***

### Silk

* [[SilkHistoryType]]
* [[SilkHistoryPeriod]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7118 | 0xB118 | [[AGENT_SILK_GACHA_PLAY]]
0x7119 | 0xB119 | [[AGENT_SILK_GACHA_EXCHANGE]]
0x711A | 0xB11A | [[AGENT_SILK_HISTORY]]
None | 0x3120 | [[AGENT_SILK_GACHA_ANNOUNCE]]
0x7121 | 0xB121 | sro_client.008A1360
None | 0x3153 | [[AGENT_SILK_UPDATE]]
None | 0x3154 | [[AGENT_SILK_NOTIFY]]

***

### Skill

* [[SkillLearnErrorCode]]
* [[SkillMasteryLearnErrorCode]]
* [[SkillWithdrawErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x70A1 | 0xB0A1 | [[AGENT_SKILL_LEARN]]
0x70A2 | 0xB0A2 | [[AGENT_SKILL_MASTERY_LEARN]]
0x7202 | 0xB202 | [[AGENT_SKILL_WITHDRAW]]
0x7203 | 0xB203 | [[AGENT_SKILL_MASTERY_WITHDRAW]]
None | 0x3204 | [[AGENT_SKILL_WITHDRAW_INFO_WND]]

***

### Stall

* [[StallAction]]
* [[StallUpdateType]]
* [[StallErrorCode]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x70B1 | 0xB0B1 | [[AGENT_STALL_CREATE]]
0x70B2 | 0xB0B2 | [[AGENT_STALL_DESTROY]]
0x70B3 | 0xB0B3 | [[AGENT_STALL_TALK]]
0x70B4 | 0xB0B4 | [[AGENT_STALL_BUY]]
0x70B5 | 0xB0B5 | [[AGENT_STALL_LEAVE]]
None | 0x30B7 | [[AGENT_STALL_ENTITY_ACTION]]
None | 0x30B8 | [[AGENT_STALL_ENTITY_CREATE]]
None | 0x30B9 | [[AGENT_STALL_ENTITY_DESTROY]]
0x70BA | 0xB0BA | [[AGENT_STALL_UPDATE]]
None | 0x30BB | [[AGENT_STALL_ENTITY_NAME]]

***

### TAP (Temple Area Points)

* [[TAPEntryType]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x74DF | 0xB4DF | [[AGENT_TAP_INFO]]
0x74E0 | 0xB4E0 | [[AGENT_TAP_UPDATE]]
None | 0x34E1 | [[AGENT_TAP_ICON]]

***

### Teleport

* [[TeleportType]]

C → S  | S → C  | Name |
:-----:|:------:| ---- |
0x7059 | 0xB059 | [[AGENT_TELEPORT_DESIGNATE]]
0x705A | 0xB05A | [[AGENT_TELEPORT_USE]]
0x705B | 0xB05B | [[AGENT_TELEPORT_CANCEL]]