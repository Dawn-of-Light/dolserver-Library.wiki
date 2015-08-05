# AbstractPacketLib.CreatePacketLibForVersion Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.AbstractPacketLib.CreatePacketLibForVersion(System.Int32,DOL.GS.GameClient,DOL.GS.GameClient.eClientVersion@)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static IPacketLib CreatePacketLibForVersion(
	int rawVersion,
	GameClient client,
	out GameClient.eClientVersion version
)
```

**VB**<br />
``` VB
Public Shared Function CreatePacketLibForVersion ( 
	rawVersion As Integer,
	client As GameClient,
	<OutAttribute> ByRef version As GameClient.eClientVersion
) As IPacketLib
```

**C++**<br />
``` C++
public:
static IPacketLib^ CreatePacketLibForVersion(
	int rawVersion, 
	GameClient^ client, 
	[OutAttribute] GameClient.eClientVersion% version
)
```

**F#**<br />
``` F#
static member CreatePacketLibForVersion : 
        rawVersion : int * 
        client : GameClient * 
        version : GameClient.eClientVersion byref -> IPacketLib 

```


#### Parameters
&nbsp;<dl><dt>rawVersion</dt><dd>Type: System.Int32<br />\[Missing <param name="rawVersion"/> documentation for "M:DOL.GS.PacketHandler.AbstractPacketLib.CreatePacketLibForVersion(System.Int32,DOL.GS.GameClient,DOL.GS.GameClient.eClientVersion@)"\]</dd><dt>client</dt><dd>Type: <a href="T_DOL_GS_GameClient">DOL.GS.GameClient</a><br />\[Missing <param name="client"/> documentation for "M:DOL.GS.PacketHandler.AbstractPacketLib.CreatePacketLibForVersion(System.Int32,DOL.GS.GameClient,DOL.GS.GameClient.eClientVersion@)"\]</dd><dt>version</dt><dd>Type: <a href="T_DOL_GS_GameClient_eClientVersion">DOL.GS.GameClient.eClientVersion</a><br />\[Missing <param name="version"/> documentation for "M:DOL.GS.PacketHandler.AbstractPacketLib.CreatePacketLibForVersion(System.Int32,DOL.GS.GameClient,DOL.GS.GameClient.eClientVersion@)"\]</dd></dl>

#### Return Value
Type: <a href="T_DOL_GS_PacketHandler_IPacketLib">IPacketLib</a><br />\[Missing <returns> documentation for "M:DOL.GS.PacketHandler.AbstractPacketLib.CreatePacketLibForVersion(System.Int32,DOL.GS.GameClient,DOL.GS.GameClient.eClientVersion@)"\]

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_AbstractPacketLib">AbstractPacketLib Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />