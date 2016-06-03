Packets used when communicating with any server (globally used).

Opcode | Flow  | Name
------ | ----- | ---- 
[[0x5000|silkroad-security]] | S → C | SERVER_GLOBAL_HANDSHAKE_SETUP_CHALLENGE
[[0x5000|silkroad-security]] | C → S | CLIENT_GLOBAL_HANDSHAKE_RESPONSE
[[0x9000|silkroad-security]] | C → S | CLIENT_GLOBAL_HANDSHAKE_ACCEPT
[[0x2001]] | S → C | SERVER_GLOBAL_MODULE_IDENTIFICATION
[[0x2001]] | C → S | CLIENT_GLOBAL_MODULE_IDENTIFICATION ([[Encrypted|silkroad-security]])
[[0x2002]] | C → S | CLIENT_GLOBAL_MODULE_KEEP_ALIVE ([[Empty]])
[[0x2005|GLOBAL_NODE]] | S → C | SERVER_GLOBAL_NODE_STATUS1  ([[Massive|0x600D]])
[[0x6005|GLOBAL_NODE]] | S → C | SERVER_GLOBAL_NODE_STATUS2  ([[Massive|0x600D]])
[[0x600D]] | S → C | SERVER_GLOBAL_MASSIVE_MESSAGE
[[0x600D]] | C → S | CLIENT_GLOBAL_MASSIVE_MESSAGE

![Global packet flow](http://i.imgur.com/qV6nLtd.png?1)