# AbstractServerRules.IsAllowedToBind Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToBind(DOL.GS.GamePlayer,DOL.Database.BindPoint)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool IsAllowedToBind(
	GamePlayer player,
	BindPoint point
)
```

**VB**<br />
``` VB
Public Overridable Function IsAllowedToBind ( 
	player As GamePlayer,
	point As BindPoint
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsAllowedToBind(
	GamePlayer^ player, 
	BindPoint^ point
)
```

**F#**<br />
``` F#
abstract IsAllowedToBind : 
        player : GamePlayer * 
        point : BindPoint -> bool 
override IsAllowedToBind : 
        player : GamePlayer * 
        point : BindPoint -> bool 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToBind(DOL.GS.GamePlayer,DOL.Database.BindPoint)"\]</dd><dt>point</dt><dd>Type: <a href="T_DOL_Database_BindPoint">DOL.Database.BindPoint</a><br />\[Missing <param name="point"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToBind(DOL.GS.GamePlayer,DOL.Database.BindPoint)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToBind(DOL.GS.GamePlayer,DOL.Database.BindPoint)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_IsAllowedToBind">IServerRules.IsAllowedToBind(GamePlayer, BindPoint)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />