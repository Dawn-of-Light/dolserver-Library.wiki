# PacketProcessor.CombinePackets Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketProcessor.CombinePackets(System.Byte[],System.Collections.Generic.Queue{System.Byte[]},System.Int32,DOL.GS.GameClient)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private static int CombinePackets(
	byte[] buf,
	Queue<byte[]> q,
	int length,
	GameClient client
)
```

**VB**<br />
``` VB
Private Shared Function CombinePackets ( 
	buf As Byte(),
	q As Queue(Of Byte()),
	length As Integer,
	client As GameClient
) As Integer
```

**C++**<br />
``` C++
private:
static int CombinePackets(
	array<unsigned char>^ buf, 
	Queue<array<unsigned char>^>^ q, 
	int length, 
	GameClient^ client
)
```

**F#**<br />
``` F#
private static member CombinePackets : 
        buf : byte[] * 
        q : Queue<byte[]> * 
        length : int * 
        client : GameClient -> int 

```


#### Parameters
&nbsp;<dl><dt>buf</dt><dd>Type: System.Byte[]<br />\[Missing <param name="buf"/> documentation for "M:DOL.GS.PacketHandler.PacketProcessor.CombinePackets(System.Byte[],System.Collections.Generic.Queue{System.Byte[]},System.Int32,DOL.GS.GameClient)"\]</dd><dt>q</dt><dd>Type: System.Collections.Generic.Queue(Byte[])<br />\[Missing <param name="q"/> documentation for "M:DOL.GS.PacketHandler.PacketProcessor.CombinePackets(System.Byte[],System.Collections.Generic.Queue{System.Byte[]},System.Int32,DOL.GS.GameClient)"\]</dd><dt>length</dt><dd>Type: System.Int32<br />\[Missing <param name="length"/> documentation for "M:DOL.GS.PacketHandler.PacketProcessor.CombinePackets(System.Byte[],System.Collections.Generic.Queue{System.Byte[]},System.Int32,DOL.GS.GameClient)"\]</dd><dt>client</dt><dd>Type: <a href="T_DOL_GS_GameClient">DOL.GS.GameClient</a><br />\[Missing <param name="client"/> documentation for "M:DOL.GS.PacketHandler.PacketProcessor.CombinePackets(System.Byte[],System.Collections.Generic.Queue{System.Byte[]},System.Int32,DOL.GS.GameClient)"\]</dd></dl>

#### Return Value
Type: Int32<br />\[Missing <returns> documentation for "M:DOL.GS.PacketHandler.PacketProcessor.CombinePackets(System.Byte[],System.Collections.Generic.Queue{System.Byte[]},System.Int32,DOL.GS.GameClient)"\]

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketProcessor">PacketProcessor Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />