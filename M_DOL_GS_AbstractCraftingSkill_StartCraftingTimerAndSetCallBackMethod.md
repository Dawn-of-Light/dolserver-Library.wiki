# AbstractCraftingSkill.StartCraftingTimerAndSetCallBackMethod Method 
 

\[Missing <summary> documentation for "M:DOL.GS.AbstractCraftingSkill.StartCraftingTimerAndSetCallBackMethod(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem},System.Int32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
protected virtual void StartCraftingTimerAndSetCallBackMethod(
	GamePlayer player,
	DBCraftedItem recipe,
	IList<DBCraftedXItem> rawMaterials,
	int craftingTime
)
```

**VB**<br />
``` VB
Protected Overridable Sub StartCraftingTimerAndSetCallBackMethod ( 
	player As GamePlayer,
	recipe As DBCraftedItem,
	rawMaterials As IList(Of DBCraftedXItem),
	craftingTime As Integer
)
```

**C++**<br />
``` C++
protected:
virtual void StartCraftingTimerAndSetCallBackMethod(
	GamePlayer^ player, 
	DBCraftedItem^ recipe, 
	IList<DBCraftedXItem^>^ rawMaterials, 
	int craftingTime
)
```

**F#**<br />
``` F#
abstract StartCraftingTimerAndSetCallBackMethod : 
        player : GamePlayer * 
        recipe : DBCraftedItem * 
        rawMaterials : IList<DBCraftedXItem> * 
        craftingTime : int -> unit 
override StartCraftingTimerAndSetCallBackMethod : 
        player : GamePlayer * 
        recipe : DBCraftedItem * 
        rawMaterials : IList<DBCraftedXItem> * 
        craftingTime : int -> unit 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.AbstractCraftingSkill.StartCraftingTimerAndSetCallBackMethod(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem},System.Int32)"\]</dd><dt>recipe</dt><dd>Type: <a href="T_DOL_Database_DBCraftedItem">DOL.Database.DBCraftedItem</a><br />\[Missing <param name="recipe"/> documentation for "M:DOL.GS.AbstractCraftingSkill.StartCraftingTimerAndSetCallBackMethod(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem},System.Int32)"\]</dd><dt>rawMaterials</dt><dd>Type: System.Collections.Generic.IList(<a href="T_DOL_Database_DBCraftedXItem">DBCraftedXItem</a>)<br />\[Missing <param name="rawMaterials"/> documentation for "M:DOL.GS.AbstractCraftingSkill.StartCraftingTimerAndSetCallBackMethod(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem},System.Int32)"\]</dd><dt>craftingTime</dt><dd>Type: System.Int32<br />\[Missing <param name="craftingTime"/> documentation for "M:DOL.GS.AbstractCraftingSkill.StartCraftingTimerAndSetCallBackMethod(DOL.GS.GamePlayer,DOL.Database.DBCraftedItem,System.Collections.Generic.IList{DOL.Database.DBCraftedXItem},System.Int32)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />