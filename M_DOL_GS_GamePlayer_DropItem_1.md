# GamePlayer.DropItem Method (eInventorySlot, WorldInventoryItem)
 

\[Missing <summary> documentation for "M:DOL.GS.GamePlayer.DropItem(DOL.GS.eInventorySlot,DOL.GS.WorldInventoryItem@)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool DropItem(
	eInventorySlot slot_pos,
	out WorldInventoryItem droppedItem
)
```

**VB**<br />
``` VB
Public Overridable Function DropItem ( 
	slot_pos As eInventorySlot,
	<OutAttribute> ByRef droppedItem As WorldInventoryItem
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool DropItem(
	eInventorySlot slot_pos, 
	[OutAttribute] WorldInventoryItem^% droppedItem
)
```

**F#**<br />
``` F#
abstract DropItem : 
        slot_pos : eInventorySlot * 
        droppedItem : WorldInventoryItem byref -> bool 
override DropItem : 
        slot_pos : eInventorySlot * 
        droppedItem : WorldInventoryItem byref -> bool 
```


#### Parameters
&nbsp;<dl><dt>slot_pos</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="slot_pos"/> documentation for "M:DOL.GS.GamePlayer.DropItem(DOL.GS.eInventorySlot,DOL.GS.WorldInventoryItem@)"\]</dd><dt>droppedItem</dt><dd>Type: <a href="T_DOL_GS_WorldInventoryItem">DOL.GS.WorldInventoryItem</a><br />\[Missing <param name="droppedItem"/> documentation for "M:DOL.GS.GamePlayer.DropItem(DOL.GS.eInventorySlot,DOL.GS.WorldInventoryItem@)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.GamePlayer.DropItem(DOL.GS.eInventorySlot,DOL.GS.WorldInventoryItem@)"\]

## See Also


#### Reference
<a href="T_DOL_GS_GamePlayer">GamePlayer Class</a><br /><a href="Overload_DOL_GS_GamePlayer_DropItem">DropItem Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />