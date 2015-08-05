# AbstractServerRules.OnLivingKilled Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnLivingKilled(DOL.GS.GameLiving,DOL.GS.GameObject)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void OnLivingKilled(
	GameLiving killedLiving,
	GameObject killer
)
```

**VB**<br />
``` VB
Public Overridable Sub OnLivingKilled ( 
	killedLiving As GameLiving,
	killer As GameObject
)
```

**C++**<br />
``` C++
public:
virtual void OnLivingKilled(
	GameLiving^ killedLiving, 
	GameObject^ killer
)
```

**F#**<br />
``` F#
abstract OnLivingKilled : 
        killedLiving : GameLiving * 
        killer : GameObject -> unit 
override OnLivingKilled : 
        killedLiving : GameLiving * 
        killer : GameObject -> unit 
```


#### Parameters
&nbsp;<dl><dt>killedLiving</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="killedLiving"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnLivingKilled(DOL.GS.GameLiving,DOL.GS.GameObject)"\]</dd><dt>killer</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="killer"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnLivingKilled(DOL.GS.GameLiving,DOL.GS.GameObject)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_OnLivingKilled">IServerRules.OnLivingKilled(GameLiving, GameObject)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />