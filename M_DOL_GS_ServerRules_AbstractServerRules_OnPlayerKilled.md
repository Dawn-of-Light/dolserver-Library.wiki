# AbstractServerRules.OnPlayerKilled Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnPlayerKilled(DOL.GS.GamePlayer,DOL.GS.GameObject)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void OnPlayerKilled(
	GamePlayer killedPlayer,
	GameObject killer
)
```

**VB**<br />
``` VB
Public Overridable Sub OnPlayerKilled ( 
	killedPlayer As GamePlayer,
	killer As GameObject
)
```

**C++**<br />
``` C++
public:
virtual void OnPlayerKilled(
	GamePlayer^ killedPlayer, 
	GameObject^ killer
)
```

**F#**<br />
``` F#
abstract OnPlayerKilled : 
        killedPlayer : GamePlayer * 
        killer : GameObject -> unit 
override OnPlayerKilled : 
        killedPlayer : GamePlayer * 
        killer : GameObject -> unit 
```


#### Parameters
&nbsp;<dl><dt>killedPlayer</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="killedPlayer"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnPlayerKilled(DOL.GS.GamePlayer,DOL.GS.GameObject)"\]</dd><dt>killer</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="killer"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnPlayerKilled(DOL.GS.GamePlayer,DOL.GS.GameObject)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_OnPlayerKilled">IServerRules.OnPlayerKilled(GamePlayer, GameObject)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />