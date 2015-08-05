# AbstractCraftingSkill.CheckSecondCraftingSkillRequirement Method 
 

\[Missing <summary> documentation for "M:DOL.GS.AbstractCraftingSkill.CheckSecondCraftingSkillRequirement(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,DOL.Database.ItemTemplate,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool CheckSecondCraftingSkillRequirement(
	GamePlayer player,
	DBCraftedItem recipe,
	ItemTemplate itemToCraft,
	IList<DBCraftedXItem> rawMaterials
)
```

**VB**<br />
``` VB
Public Overridable Function CheckSecondCraftingSkillRequirement ( 
	player As GamePlayer,
	recipe As DBCraftedItem,
	itemToCraft As ItemTemplate,
	rawMaterials As IList(Of DBCraftedXItem)
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool CheckSecondCraftingSkillRequirement(
	GamePlayer^ player, 
	DBCraftedItem^ recipe, 
	ItemTemplate^ itemToCraft, 
	IList<DBCraftedXItem^>^ rawMaterials
)
```

**F#**<br />
``` F#
abstract CheckSecondCraftingSkillRequirement : 
        player : GamePlayer * 
        recipe : DBCraftedItem * 
        itemToCraft : ItemTemplate * 
        rawMaterials : IList<DBCraftedXItem> -> bool 
override CheckSecondCraftingSkillRequirement : 
        player : GamePlayer * 
        recipe : DBCraftedItem * 
        itemToCraft : ItemTemplate * 
        rawMaterials : IList<DBCraftedXItem> -> bool 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.AbstractCraftingSkill.CheckSecondCraftingSkillRequirement(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,DOL.Database.ItemTemplate,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem})"\]</dd><dt>recipe</dt><dd>Type: <a href="T_DOL_Database_DBCraftedItem">DOL.Database.DBCraftedItem</a><br />\[Missing <param name="recipe"/> documentation for "M:DOL.GS.AbstractCraftingSkill.CheckSecondCraftingSkillRequirement(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,DOL.Database.ItemTemplate,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem})"\]</dd><dt>itemToCraft</dt><dd>Type: <a href="T_DOL_Database_ItemTemplate">DOL.Database.ItemTemplate</a><br />\[Missing <param name="itemToCraft"/> documentation for "M:DOL.GS.AbstractCraftingSkill.CheckSecondCraftingSkillRequirement(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,DOL.Database.ItemTemplate,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem})"\]</dd><dt>rawMaterials</dt><dd>Type: System.Collections.Generic.IList(<a href="T_DOL_Database_DBCraftedXItem">DBCraftedXItem</a>)<br />\[Missing <param name="rawMaterials"/> documentation for "M:DOL.GS.AbstractCraftingSkill.CheckSecondCraftingSkillRequirement(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,DOL.Database.ItemTemplate,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem})"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.AbstractCraftingSkill.CheckSecondCraftingSkillRequirement(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,DOL.Database.ItemTemplate,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem})"\]

## See Also


#### Reference
<a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />