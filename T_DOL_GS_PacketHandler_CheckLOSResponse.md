# CheckLOSResponse Delegate
 

\[Missing <summary> documentation for "T:DOL.GS.PacketHandler.CheckLOSResponse"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public delegate void CheckLOSResponse(
	GamePlayer player,
	ushort response,
	ushort targetOID
)
```

**VB**<br />
``` VB
Public Delegate Sub CheckLOSResponse ( 
	player As GamePlayer,
	response As UShort,
	targetOID As UShort
)
```

**C++**<br />
``` C++
public delegate void CheckLOSResponse(
	GamePlayer^ player, 
	unsigned short response, 
	unsigned short targetOID
)
```

**F#**<br />
``` F#
type CheckLOSResponse = 
    delegate of 
        player : GamePlayer * 
        response : uint16 * 
        targetOID : uint16 -> unit
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br /></dd><dt>response</dt><dd>Type: System.UInt16<br /></dd><dt>targetOID</dt><dd>Type: System.UInt16<br /></dd></dl>

## See Also


#### Reference
<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />