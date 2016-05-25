Packets used when communicating with DownloadServer

Opcode | Direction | Name |
------ | --------- | ---- |
[[0x6004|DOWNLOAD_FILE#request]] | C → S | CLIENT_DOWNLOAD_FILE_REQUEST
[[0x1001|DOWNLOAD_FILE#chunk]] | S → C | CLIENT_DOWNLOAD_FILE_CHUNK
[[0xA004|DOWNLOAD_FILE#complete]] | C → S | CLIENT_DOWNLOAD_FILE_COMPLETE

![DownloadServer_PacketFlow](http://i.imgur.com/quEGBew.png)