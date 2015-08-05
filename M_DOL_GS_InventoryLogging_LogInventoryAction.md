# InventoryLogging.LogInventoryAction Method (GameObject, GameObject, eInventoryActionType, ItemTemplate, Int32)
 

\[Missing <summary> documentation for "M:DOL.GS.InventoryLogging.LogInventoryAction(DOL.GS.GameObject,DOL.GS.GameObject,DOL.GS.eInventoryActionType,DOL.Database.ItemTemplate,System.Int32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static void LogInventoryAction(
	GameObject source,
	GameObject destination,
	eInventoryActionType type,
	ItemTemplate item,
	int count = 1
)
```

**VB**<br />
``` VB
Public Shared Sub LogInventoryAction ( 
	source As GameObject,
	destination As GameObject,
	type As eInventoryActionType,
	item As ItemTemplate,
	Optional count As Integer = 1
)
```

**C++**<br />
``` C++
public:
static void LogInventoryAction(
	GameObject^ source, 
	GameObject^ destination, 
	eInventoryActionType type, 
	ItemTemplate^ item, 
	int count = 1
)
```

**F#**<br />
``` F#
static member LogInventoryAction : 
        source : GameObject * 
        destination : GameObject * 
        type : eInventoryActionType * 
        item : ItemTemplate * 
        ?count : int 
(* Defaults:
        let _count = defaultArg count 1
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="source"/> documentation for "M:DOL.GS.InventoryLogging.LogInventoryAction(DOL.GS.GameObject,DOL.GS.GameObject,DOL.GS.eInventoryActionType,DOL.Database.ItemTemplate,System.Int32)"\]</dd><dt>destination</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="destination"/> documentation for "M:DOL.GS.InventoryLogging.LogInventoryAction(DOL.GS.GameObject,DOL.GS.GameObject,DOL.GS.eInventoryActionType,DOL.Database.ItemTemplate,System.Int32)"\]</dd><dt>type</dt><dd>Type: <a href="T_DOL_GS_eInventoryActionType">DOL.GS.eInventoryActionType</a><br />\[Missing <param name="type"/> documentation for "M:DOL.GS.InventoryLogging.LogInventoryAction(DOL.GS.GameObject,DOL.GS.GameObject,DOL.GS.eInventoryActionType,DOL.Database.ItemTemplate,System.Int32)"\]</dd><dt>item</dt><dd>Type: <a href="T_DOL_Database_ItemTemplate">DOL.Database.ItemTemplate</a><br />\[Missing <param name="item"/> documentation for "M:DOL.GS.InventoryLogging.LogInventoryAction(DOL.GS.GameObject,DOL.GS.GameObject,DOL.GS.eInventoryActionType,DOL.Database.ItemTemplate,System.Int32)"\]</dd><dt>count (Optional)</dt><dd>Type: System.Int32<br />\[Missing <param name="count"/> documentation for "M:DOL.GS.InventoryLogging.LogInventoryAction(DOL.GS.GameObject,DOL.GS.GameObject,DOL.GS.eInventoryActionType,DOL.Database.ItemTemplate,System.Int32)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_InventoryLogging">InventoryLogging Class</a><br /><a href="Overload_DOL_GS_InventoryLogging_LogInventoryAction">LogInventoryAction Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />