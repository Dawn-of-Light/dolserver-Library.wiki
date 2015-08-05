# CustomDialogResponse Delegate
 

\[Missing <summary> documentation for "T:DOL.GS.PacketHandler.CustomDialogResponse"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public delegate void CustomDialogResponse(
	GamePlayer player,
	byte response
)
```

**VB**<br />
``` VB
Public Delegate Sub CustomDialogResponse ( 
	player As GamePlayer,
	response As Byte
)
```

**C++**<br />
``` C++
public delegate void CustomDialogResponse(
	GamePlayer^ player, 
	unsigned char response
)
```

**F#**<br />
``` F#
type CustomDialogResponse = 
    delegate of 
        player : GamePlayer * 
        response : byte -> unit
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br /></dd><dt>response</dt><dd>Type: System.Byte<br /></dd></dl>

## See Also


#### Reference
<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />