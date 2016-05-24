Packets used when communicating with any server (globally used).

Opcode | Flag      | Flow  | Name
------ | --------- | ----- | ---- 
[[0x5000]] | None | S → C | SERVER_GLOBAL_HANDSHAKE_SETUP_CHALLENGE
[[0x5000]] | None | C → S | CLIENT_GLOBAL_HANDSHAKE_RESPONSE
[[0x9000]] | None | C → S | CLIENT_GLOBAL_HANDSHAKE_ACCEPT
[[0x2001]] | None | S → C | SERVER_GLOBAL_MODULE_IDENTIFICATION
[[0x2001]] | Encrypted | C → S | CLIENT_GLOBAL_MODULE_IDENTIFICATION
[[0x2002]] | None | C → S | CLIENT_GLOBAL_MODULE_KEEP_ALIVE
[[0x600D]] | None | S → C | SERVER_GLOBAL_MASSIVE_MESSAGE
[[0x600D]] | None | C → S | CLIENT_GLOBAL_MASSIVE_MESSAGE

![Global packet flow](http://i.imgur.com/qV6nLtd.png?1)