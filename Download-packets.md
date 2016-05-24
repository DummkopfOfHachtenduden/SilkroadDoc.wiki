Packets used when communicating with DownloadServer

Opcode | Direction | Name |
------ | --------- | ---- |
0x6004 | C → S | CLIENT_DOWNLOAD_FILE_REQUEST
0x1001 | S → C | CLIENT_DOWNLOAD_FILE_DATA_CHUNK
0xA004 | C → S | CLIENT_DOWNLOAD_FILE_COMPLETE

![DownloadServer_PacketFlow](http://i.imgur.com/quEGBew.png)