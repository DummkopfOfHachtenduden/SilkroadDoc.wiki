```csharp
12      byte[]  Header                      // JMXVMAPT1001
9216    byte[]  shadowMapTiles              // 96 * 96 tiles with 20 units in size
4       uint    shadowTextureBufferLength
4       uint    shadowTextureType           // 3 = DDS
*       byte[]  shadowTextureBuffer         // Texture data
```

### Remarks
shadowMapTiles is used to determine whether or not dynamic shadow casters should cast or be rendered with shadow tone.

![ShadowTexture](http://i.imgur.com/HJSJ6yA.png)
![Minimap_ShadowApplied](http://i.imgur.com/xh1p2zr.png)