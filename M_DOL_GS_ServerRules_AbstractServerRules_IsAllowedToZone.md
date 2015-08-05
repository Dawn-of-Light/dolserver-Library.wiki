# AbstractServerRules.IsAllowedToZone Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToZone(DOL.GS.GamePlayer,DOL.GS.Region)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool IsAllowedToZone(
	GamePlayer player,
	Region region
)
```

**VB**<br />
``` VB
Public Overridable Function IsAllowedToZone ( 
	player As GamePlayer,
	region As Region
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsAllowedToZone(
	GamePlayer^ player, 
	Region^ region
)
```

**F#**<br />
``` F#
abstract IsAllowedToZone : 
        player : GamePlayer * 
        region : Region -> bool 
override IsAllowedToZone : 
        player : GamePlayer * 
        region : Region -> bool 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToZone(DOL.GS.GamePlayer,DOL.GS.Region)"\]</dd><dt>region</dt><dd>Type: <a href="T_DOL_GS_Region">DOL.GS.Region</a><br />\[Missing <param name="region"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToZone(DOL.GS.GamePlayer,DOL.GS.Region)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToZone(DOL.GS.GamePlayer,DOL.GS.Region)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_IsAllowedToZone">IServerRules.IsAllowedToZone(GamePlayer, Region)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />