# PacketEncoding168.EncryptPacket Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketEncoding168.EncryptPacket(System.Byte[],System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public byte[] EncryptPacket(
	byte[] content,
	bool udpPacket
)
```

**VB**<br />
``` VB
Public Function EncryptPacket ( 
	content As Byte(),
	udpPacket As Boolean
) As Byte()
```

**C++**<br />
``` C++
public:
virtual array<unsigned char>^ EncryptPacket(
	array<unsigned char>^ content, 
	bool udpPacket
) sealed
```

**F#**<br />
``` F#
abstract EncryptPacket : 
        content : byte[] * 
        udpPacket : bool -> byte[] 
override EncryptPacket : 
        content : byte[] * 
        udpPacket : bool -> byte[] 
```


#### Parameters
&nbsp;<dl><dt>content</dt><dd>Type: System.Byte[]<br />\[Missing <param name="content"/> documentation for "M:DOL.GS.PacketHandler.PacketEncoding168.EncryptPacket(System.Byte[],System.Boolean)"\]</dd><dt>udpPacket</dt><dd>Type: System.Boolean<br />\[Missing <param name="udpPacket"/> documentation for "M:DOL.GS.PacketHandler.PacketEncoding168.EncryptPacket(System.Byte[],System.Boolean)"\]</dd></dl>

#### Return Value
Type: Byte[]<br />\[Missing <returns> documentation for "M:DOL.GS.PacketHandler.PacketEncoding168.EncryptPacket(System.Byte[],System.Boolean)"\]

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketEncoding_EncryptPacket">IPacketEncoding.EncryptPacket(Byte[], Boolean)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketEncoding168">PacketEncoding168 Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />