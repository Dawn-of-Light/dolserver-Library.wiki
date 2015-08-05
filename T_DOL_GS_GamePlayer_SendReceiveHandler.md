# GamePlayer.SendReceiveHandler Delegate
 

\[Missing <summary> documentation for "T:DOL.GS.GamePlayer.SendReceiveHandler"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public delegate bool SendReceiveHandler(
	GamePlayer source,
	GamePlayer receiver,
	string str
)
```

**VB**<br />
``` VB
Public Delegate Function SendReceiveHandler ( 
	source As GamePlayer,
	receiver As GamePlayer,
	str As String
) As Boolean
```

**C++**<br />
``` C++
public delegate bool SendReceiveHandler(
	GamePlayer^ source, 
	GamePlayer^ receiver, 
	String^ str
)
```

**F#**<br />
``` F#
type SendReceiveHandler = 
    delegate of 
        source : GamePlayer * 
        receiver : GamePlayer * 
        str : string -> bool
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br /></dd><dt>receiver</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br /></dd><dt>str</dt><dd>Type: System.String<br /></dd></dl>

#### Return Value
Type: Boolean

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />