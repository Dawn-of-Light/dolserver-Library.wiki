# PacketProcessor.CalculateChecksum Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketProcessor.CalculateChecksum(System.Byte[],System.Int32,System.Int32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static ushort CalculateChecksum(
	byte[] packet,
	int dataOffset,
	int dataSize
)
```

**VB**<br />
``` VB
Public Shared Function CalculateChecksum ( 
	packet As Byte(),
	dataOffset As Integer,
	dataSize As Integer
) As UShort
```

**C++**<br />
``` C++
public:
static unsigned short CalculateChecksum(
	array<unsigned char>^ packet, 
	int dataOffset, 
	int dataSize
)
```

**F#**<br />
``` F#
static member CalculateChecksum : 
        packet : byte[] * 
        dataOffset : int * 
        dataSize : int -> uint16 

```


#### Parameters
&nbsp;<dl><dt>packet</dt><dd>Type: System.Byte[]<br />\[Missing <param name="packet"/> documentation for "M:DOL.GS.PacketHandler.PacketProcessor.CalculateChecksum(System.Byte[],System.Int32,System.Int32)"\]</dd><dt>dataOffset</dt><dd>Type: System.Int32<br />\[Missing <param name="dataOffset"/> documentation for "M:DOL.GS.PacketHandler.PacketProcessor.CalculateChecksum(System.Byte[],System.Int32,System.Int32)"\]</dd><dt>dataSize</dt><dd>Type: System.Int32<br />\[Missing <param name="dataSize"/> documentation for "M:DOL.GS.PacketHandler.PacketProcessor.CalculateChecksum(System.Byte[],System.Int32,System.Int32)"\]</dd></dl>

#### Return Value
Type: UInt16<br />\[Missing <returns> documentation for "M:DOL.GS.PacketHandler.PacketProcessor.CalculateChecksum(System.Byte[],System.Int32,System.Int32)"\]

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketProcessor">PacketProcessor Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />