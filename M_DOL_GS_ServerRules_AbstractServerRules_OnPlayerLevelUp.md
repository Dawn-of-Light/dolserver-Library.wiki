# AbstractServerRules.OnPlayerLevelUp Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnPlayerLevelUp(DOL.GS.GamePlayer,System.Int32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void OnPlayerLevelUp(
	GamePlayer player,
	int previousLevel
)
```

**VB**<br />
``` VB
Public Overridable Sub OnPlayerLevelUp ( 
	player As GamePlayer,
	previousLevel As Integer
)
```

**C++**<br />
``` C++
public:
virtual void OnPlayerLevelUp(
	GamePlayer^ player, 
	int previousLevel
)
```

**F#**<br />
``` F#
abstract OnPlayerLevelUp : 
        player : GamePlayer * 
        previousLevel : int -> unit 
override OnPlayerLevelUp : 
        player : GamePlayer * 
        previousLevel : int -> unit 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnPlayerLevelUp(DOL.GS.GamePlayer,System.Int32)"\]</dd><dt>previousLevel</dt><dd>Type: System.Int32<br />\[Missing <param name="previousLevel"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnPlayerLevelUp(DOL.GS.GamePlayer,System.Int32)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_OnPlayerLevelUp">IServerRules.OnPlayerLevelUp(GamePlayer, Int32)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />