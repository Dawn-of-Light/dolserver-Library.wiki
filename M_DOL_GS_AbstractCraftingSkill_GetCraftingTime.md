# AbstractCraftingSkill.GetCraftingTime Method 
 

\[Missing <summary> documentation for "M:DOL.GS.AbstractCraftingSkill.GetCraftingTime(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual int GetCraftingTime(
	GamePlayer player,
	DBCraftedItem recipe,
	IList<DBCraftedXItem> rawMaterials
)
```

**VB**<br />
``` VB
Public Overridable Function GetCraftingTime ( 
	player As GamePlayer,
	recipe As DBCraftedItem,
	rawMaterials As IList(Of DBCraftedXItem)
) As Integer
```

**C++**<br />
``` C++
public:
virtual int GetCraftingTime(
	GamePlayer^ player, 
	DBCraftedItem^ recipe, 
	IList<DBCraftedXItem^>^ rawMaterials
)
```

**F#**<br />
``` F#
abstract GetCraftingTime : 
        player : GamePlayer * 
        recipe : DBCraftedItem * 
        rawMaterials : IList<DBCraftedXItem> -> int 
override GetCraftingTime : 
        player : GamePlayer * 
        recipe : DBCraftedItem * 
        rawMaterials : IList<DBCraftedXItem> -> int 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.AbstractCraftingSkill.GetCraftingTime(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem})"\]</dd><dt>recipe</dt><dd>Type: <a href="T_DOL_Database_DBCraftedItem">DOL.Database.DBCraftedItem</a><br />\[Missing <param name="recipe"/> documentation for "M:DOL.GS.AbstractCraftingSkill.GetCraftingTime(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem})"\]</dd><dt>rawMaterials</dt><dd>Type: System.Collections.Generic.IList(<a href="T_DOL_Database_DBCraftedXItem">DBCraftedXItem</a>)<br />\[Missing <param name="rawMaterials"/> documentation for "M:DOL.GS.AbstractCraftingSkill.GetCraftingTime(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem})"\]</dd></dl>

#### Return Value
Type: Int32<br />\[Missing <returns> documentation for "M:DOL.GS.AbstractCraftingSkill.GetCraftingTime(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem})"\]

## See Also


#### Reference
<a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />