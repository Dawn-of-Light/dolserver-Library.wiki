# ItemDroppedEventArgs Constructor 
 

Initializes a new instance of the <a href="T_DOL_Events_ItemDroppedEventArgs">ItemDroppedEventArgs</a> class

**Namespace:**&nbsp;<a href="N_DOL_Events">DOL.Events</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public ItemDroppedEventArgs(
	InventoryItem sourceItem,
	WorldInventoryItem groundItem
)
```

**VB**<br />
``` VB
Public Sub New ( 
	sourceItem As InventoryItem,
	groundItem As WorldInventoryItem
)
```

**C++**<br />
``` C++
public:
ItemDroppedEventArgs(
	InventoryItem^ sourceItem, 
	WorldInventoryItem^ groundItem
)
```

**F#**<br />
``` F#
new : 
        sourceItem : InventoryItem * 
        groundItem : WorldInventoryItem -> ItemDroppedEventArgs
```


#### Parameters
&nbsp;<dl><dt>sourceItem</dt><dd>Type: <a href="T_DOL_Database_InventoryItem">DOL.Database.InventoryItem</a><br />\[Missing <param name="sourceItem"/> documentation for "M:DOL.Events.ItemDroppedEventArgs.#ctor(DOL.Database.InventoryItem,DOL.GS.WorldInventoryItem)"\]</dd><dt>groundItem</dt><dd>Type: <a href="T_DOL_GS_WorldInventoryItem">DOL.GS.WorldInventoryItem</a><br />\[Missing <param name="groundItem"/> documentation for "M:DOL.Events.ItemDroppedEventArgs.#ctor(DOL.Database.InventoryItem,DOL.GS.WorldInventoryItem)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_Events_ItemDroppedEventArgs">ItemDroppedEventArgs Class</a><br /><a href="N_DOL_Events">DOL.Events Namespace</a><br />