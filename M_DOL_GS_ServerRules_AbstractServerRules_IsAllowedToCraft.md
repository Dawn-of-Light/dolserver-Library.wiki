# AbstractServerRules.IsAllowedToCraft Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToCraft(DOL.GS.GamePlayer,DOL.Database.ItemTemplate)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool IsAllowedToCraft(
	GamePlayer player,
	ItemTemplate item
)
```

**VB**<br />
``` VB
Public Overridable Function IsAllowedToCraft ( 
	player As GamePlayer,
	item As ItemTemplate
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsAllowedToCraft(
	GamePlayer^ player, 
	ItemTemplate^ item
)
```

**F#**<br />
``` F#
abstract IsAllowedToCraft : 
        player : GamePlayer * 
        item : ItemTemplate -> bool 
override IsAllowedToCraft : 
        player : GamePlayer * 
        item : ItemTemplate -> bool 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToCraft(DOL.GS.GamePlayer,DOL.Database.ItemTemplate)"\]</dd><dt>item</dt><dd>Type: <a href="T_DOL_Database_ItemTemplate">DOL.Database.ItemTemplate</a><br />\[Missing <param name="item"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToCraft(DOL.GS.GamePlayer,DOL.Database.ItemTemplate)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToCraft(DOL.GS.GamePlayer,DOL.Database.ItemTemplate)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_IsAllowedToCraft">IServerRules.IsAllowedToCraft(GamePlayer, ItemTemplate)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />