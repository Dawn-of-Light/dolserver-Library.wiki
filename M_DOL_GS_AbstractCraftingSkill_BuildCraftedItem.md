# AbstractCraftingSkill.BuildCraftedItem Method 
 

\[Missing <summary> documentation for "M:DOL.GS.AbstractCraftingSkill.BuildCraftedItem(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,DOL.Database.ItemTemplate)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
protected virtual void BuildCraftedItem(
	GamePlayer player,
	DBCraftedItem recipe,
	ItemTemplate itemToCraft
)
```

**VB**<br />
``` VB
Protected Overridable Sub BuildCraftedItem ( 
	player As GamePlayer,
	recipe As DBCraftedItem,
	itemToCraft As ItemTemplate
)
```

**C++**<br />
``` C++
protected:
virtual void BuildCraftedItem(
	GamePlayer^ player, 
	DBCraftedItem^ recipe, 
	ItemTemplate^ itemToCraft
)
```

**F#**<br />
``` F#
abstract BuildCraftedItem : 
        player : GamePlayer * 
        recipe : DBCraftedItem * 
        itemToCraft : ItemTemplate -> unit 
override BuildCraftedItem : 
        player : GamePlayer * 
        recipe : DBCraftedItem * 
        itemToCraft : ItemTemplate -> unit 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.AbstractCraftingSkill.BuildCraftedItem(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,DOL.Database.ItemTemplate)"\]</dd><dt>recipe</dt><dd>Type: <a href="T_DOL_Database_DBCraftedItem">DOL.Database.DBCraftedItem</a><br />\[Missing <param name="recipe"/> documentation for "M:DOL.GS.AbstractCraftingSkill.BuildCraftedItem(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,DOL.Database.ItemTemplate)"\]</dd><dt>itemToCraft</dt><dd>Type: <a href="T_DOL_Database_ItemTemplate">DOL.Database.ItemTemplate</a><br />\[Missing <param name="itemToCraft"/> documentation for "M:DOL.GS.AbstractCraftingSkill.BuildCraftedItem(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,DOL.Database.ItemTemplate)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />