Packets used when communicating with GatewayServer

### Patch
 Opcode | Direction | Name |
------ | --------- | ---- |
[[0x6100|GATEWAY_PATCH#request]] | C → S | CLIENT_GATEWAY_PATCH_REQUEST ([[Massive|0x600D]])
[[0xA100|GATEWAY_PATCH#response]] | S → C | SERVER_GATEWAY_PATCH_RESPONSE ([[Encrypted|silkroad-security]])

### Notice (News)
Opcode | Direction | Name |
------ | --------- | ---- |
[[0x6104|GATEWAY_NOTICE#request]] | C → S | CLIENT_GATEWAY_NOTICE_REQUEST
[[0xA104|GATEWAY_NOTICE#response]] | S → C | SERVER_GATEWAY_NOTICE_RESPONSE

### Shards (Server list)
Opcode | Direction | Name |
------ | --------- | ---- |
[[0x6101|GATEWAY_SHARD_LIST#request]] | C → S | CLIENT_GATEWAY_SHARD_LIST_REQUEST ([[Encrypted|silkroad-security]], [[Empty]])
[[0xA101|GATEWAY_SHARD_LIST#response]] | S → C | SERVER_GATEWAY_SHARD_LIST_RESPONSE
[[0x6106|GATEWAY_SHARD_LIST#ping-request]] | C → S | CLIENT_GATEWAY_SHARD_LIST_PING_REQUEST
[[0xA106|GATEWAY_SHARD_LIST#ping-response]] | S → C | SERVER_GATEWAY_SHARD_LIST_PING_RESPONSE

### Login
Opcode | Direction | Name |
------ | --------- | ---- |
[[0x6102|GATEWAY_LOGIN#request]] | C → S | CLIENT_GATEWAY_LOGIN_REQUEST ([[Encrypted|silkroad-security]])
[[0x2322|GATEWAY_LOGIN#ibuv-challenge]] | S → C | SERVER_GATEWAY_LOGIN_IBUV_CHALLENGE
[[0x6323|GATEWAY_LOGIN#ibuv-confirm-request]] | C → S | CLIENT_GATEWAY_LOGIN_IBUV_CONFIRM_REQUEST
[[0xA323|GATEWAY_LOGIN#ibuv-confirm-response]] | S → C | SERVER_GATEWAY_LOGIN_IBUV_CONFIRM_RESPONSE
[[0xA102|GATEWAY_LOGIN#response]] | S → C | SERVER_GATEWAY_LOGIN_RESPONSE
> IBUV stands for "**I**mage **B**ased **U**ser **V**erification"

![GatewayServerFlow](http://i.imgur.com/LJ8gtog.png)