# AbstractServerRules.CheckAbilityToUseItem Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.CheckAbilityToUseItem(DOL.GS.GameLiving,DOL.Database.ItemTemplate)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool CheckAbilityToUseItem(
	GameLiving living,
	ItemTemplate item
)
```

**VB**<br />
``` VB
Public Overridable Function CheckAbilityToUseItem ( 
	living As GameLiving,
	item As ItemTemplate
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool CheckAbilityToUseItem(
	GameLiving^ living, 
	ItemTemplate^ item
)
```

**F#**<br />
``` F#
abstract CheckAbilityToUseItem : 
        living : GameLiving * 
        item : ItemTemplate -> bool 
override CheckAbilityToUseItem : 
        living : GameLiving * 
        item : ItemTemplate -> bool 
```


#### Parameters
&nbsp;<dl><dt>living</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="living"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.CheckAbilityToUseItem(DOL.GS.GameLiving,DOL.Database.ItemTemplate)"\]</dd><dt>item</dt><dd>Type: <a href="T_DOL_Database_ItemTemplate">DOL.Database.ItemTemplate</a><br />\[Missing <param name="item"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.CheckAbilityToUseItem(DOL.GS.GameLiving,DOL.Database.ItemTemplate)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.CheckAbilityToUseItem(DOL.GS.GameLiving,DOL.Database.ItemTemplate)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_CheckAbilityToUseItem">IServerRules.CheckAbilityToUseItem(GameLiving, ItemTemplate)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />