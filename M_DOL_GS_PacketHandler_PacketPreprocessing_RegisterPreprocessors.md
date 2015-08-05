# PacketPreprocessing.RegisterPreprocessors Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketPreprocessing.RegisterPreprocessors(System.Int32,System.Func{DOL.GS.GameClient,DOL.GS.GSPacketIn,System.Boolean})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static void RegisterPreprocessors(
	int preprocessorId,
	Func<GameClient, GSPacketIn, bool> preprocessorFunc
)
```

**VB**<br />
``` VB
Public Shared Sub RegisterPreprocessors ( 
	preprocessorId As Integer,
	preprocessorFunc As Func(Of GameClient, GSPacketIn, Boolean)
)
```

**C++**<br />
``` C++
public:
static void RegisterPreprocessors(
	int preprocessorId, 
	Func<GameClient^, GSPacketIn^, bool>^ preprocessorFunc
)
```

**F#**<br />
``` F#
static member RegisterPreprocessors : 
        preprocessorId : int * 
        preprocessorFunc : Func<GameClient, GSPacketIn, bool> -> unit 

```


#### Parameters
&nbsp;<dl><dt>preprocessorId</dt><dd>Type: System.Int32<br />\[Missing <param name="preprocessorId"/> documentation for "M:DOL.GS.PacketHandler.PacketPreprocessing.RegisterPreprocessors(System.Int32,System.Func{DOL.GS.GameClient,DOL.GS.GSPacketIn,System.Boolean})"\]</dd><dt>preprocessorFunc</dt><dd>Type: System.Func(<a href="T_DOL_GS_GameClient">GameClient</a>, <a href="T_DOL_GS_GSPacketIn">GSPacketIn</a>, Boolean)<br />\[Missing <param name="preprocessorFunc"/> documentation for "M:DOL.GS.PacketHandler.PacketPreprocessing.RegisterPreprocessors(System.Int32,System.Func{DOL.GS.GameClient,DOL.GS.GSPacketIn,System.Boolean})"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketPreprocessing">PacketPreprocessing Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />