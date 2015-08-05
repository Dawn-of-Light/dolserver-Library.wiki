# AbstractServerRules.OnNPCKilled Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnNPCKilled(DOL.GS.GameNPC,DOL.GS.GameObject)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void OnNPCKilled(
	GameNPC killedNPC,
	GameObject killer
)
```

**VB**<br />
``` VB
Public Overridable Sub OnNPCKilled ( 
	killedNPC As GameNPC,
	killer As GameObject
)
```

**C++**<br />
``` C++
public:
virtual void OnNPCKilled(
	GameNPC^ killedNPC, 
	GameObject^ killer
)
```

**F#**<br />
``` F#
abstract OnNPCKilled : 
        killedNPC : GameNPC * 
        killer : GameObject -> unit 
override OnNPCKilled : 
        killedNPC : GameNPC * 
        killer : GameObject -> unit 
```


#### Parameters
&nbsp;<dl><dt>killedNPC</dt><dd>Type: <a href="T_DOL_GS_GameNPC">DOL.GS.GameNPC</a><br />\[Missing <param name="killedNPC"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnNPCKilled(DOL.GS.GameNPC,DOL.GS.GameObject)"\]</dd><dt>killer</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="killer"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnNPCKilled(DOL.GS.GameNPC,DOL.GS.GameObject)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_OnNPCKilled">IServerRules.OnNPCKilled(GameNPC, GameObject)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />