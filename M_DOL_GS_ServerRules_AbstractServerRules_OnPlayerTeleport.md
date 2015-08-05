# AbstractServerRules.OnPlayerTeleport Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnPlayerTeleport(DOL.GS.GamePlayer,DOL.GS.GameLocation,DOL.Database.Teleport)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void OnPlayerTeleport(
	GamePlayer player,
	GameLocation source,
	Teleport destination
)
```

**VB**<br />
``` VB
Public Overridable Sub OnPlayerTeleport ( 
	player As GamePlayer,
	source As GameLocation,
	destination As Teleport
)
```

**C++**<br />
``` C++
public:
virtual void OnPlayerTeleport(
	GamePlayer^ player, 
	GameLocation^ source, 
	Teleport^ destination
)
```

**F#**<br />
``` F#
abstract OnPlayerTeleport : 
        player : GamePlayer * 
        source : GameLocation * 
        destination : Teleport -> unit 
override OnPlayerTeleport : 
        player : GamePlayer * 
        source : GameLocation * 
        destination : Teleport -> unit 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnPlayerTeleport(DOL.GS.GamePlayer,DOL.GS.GameLocation,DOL.Database.Teleport)"\]</dd><dt>source</dt><dd>Type: <a href="T_DOL_GS_GameLocation">DOL.GS.GameLocation</a><br />\[Missing <param name="source"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnPlayerTeleport(DOL.GS.GamePlayer,DOL.GS.GameLocation,DOL.Database.Teleport)"\]</dd><dt>destination</dt><dd>Type: <a href="T_DOL_Database_Teleport">DOL.Database.Teleport</a><br />\[Missing <param name="destination"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.OnPlayerTeleport(DOL.GS.GamePlayer,DOL.GS.GameLocation,DOL.Database.Teleport)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_OnPlayerTeleport">IServerRules.OnPlayerTeleport(GamePlayer, GameLocation, Teleport)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />