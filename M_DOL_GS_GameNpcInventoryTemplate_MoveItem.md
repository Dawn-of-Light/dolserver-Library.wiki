# GameNpcInventoryTemplate.MoveItem Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameNpcInventoryTemplate.MoveItem(DOL.GS.eInventorySlot,DOL.GS.eInventorySlot,System.Int32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override bool MoveItem(
	eInventorySlot fromSlot,
	eInventorySlot toSlot,
	int itemCount
)
```

**VB**<br />
``` VB
Public Overrides Function MoveItem ( 
	fromSlot As eInventorySlot,
	toSlot As eInventorySlot,
	itemCount As Integer
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool MoveItem(
	eInventorySlot fromSlot, 
	eInventorySlot toSlot, 
	int itemCount
) override
```

**F#**<br />
``` F#
abstract MoveItem : 
        fromSlot : eInventorySlot * 
        toSlot : eInventorySlot * 
        itemCount : int -> bool 
override MoveItem : 
        fromSlot : eInventorySlot * 
        toSlot : eInventorySlot * 
        itemCount : int -> bool 
```


#### Parameters
&nbsp;<dl><dt>fromSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="fromSlot"/> documentation for "M:DOL.GS.GameNpcInventoryTemplate.MoveItem(DOL.GS.eInventorySlot,DOL.GS.eInventorySlot,System.Int32)"\]</dd><dt>toSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="toSlot"/> documentation for "M:DOL.GS.GameNpcInventoryTemplate.MoveItem(DOL.GS.eInventorySlot,DOL.GS.eInventorySlot,System.Int32)"\]</dd><dt>itemCount</dt><dd>Type: System.Int32<br />\[Missing <param name="itemCount"/> documentation for "M:DOL.GS.GameNpcInventoryTemplate.MoveItem(DOL.GS.eInventorySlot,DOL.GS.eInventorySlot,System.Int32)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.GameNpcInventoryTemplate.MoveItem(DOL.GS.eInventorySlot,DOL.GS.eInventorySlot,System.Int32)"\]

#### Implements
<a href="M_DOL_GS_IGameInventory_MoveItem">IGameInventory.MoveItem(eInventorySlot, eInventorySlot, Int32)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_GameNpcInventoryTemplate">GameNpcInventoryTemplate Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />