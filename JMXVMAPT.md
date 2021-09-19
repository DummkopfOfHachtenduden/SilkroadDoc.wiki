JMXVMAPT represents a baked terrain lightmap. It also includes a simplified per tile lightMap that is used to determine if dynamic objects are in shadow.

```cs
12      byte[]  signature            // "JMXVMAPT1001"
9216    byte[]  lightMap             // per tile lighting [96 * 96 = 9216 ::: 96 * 20 = 1920 units]
4       int     lightMapBufferSize   // in bytes
4       int     lightMapType         // 3 = DDS
*       byte[]  lightMapBuffer       // TextureBuffer
```

### Remarks
lightMap is used to determine whether or not dynamic shadow casters should cast or be rendered with shadow tone.

![ShadowTexture](http://i.imgur.com/HJSJ6yA.png)
![Minimap_ShadowApplied](http://i.imgur.com/xh1p2zr.png)
> Probably flipped or rotated incorrectly in these images.