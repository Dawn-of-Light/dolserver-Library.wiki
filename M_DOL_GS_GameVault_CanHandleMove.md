# GameVault.CanHandleMove Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameVault.CanHandleMove(DOL.GS.GamePlayer,System.UInt16,System.UInt16)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool CanHandleMove(
	GamePlayer player,
	ushort fromSlot,
	ushort toSlot
)
```

**VB**<br />
``` VB
Public Overridable Function CanHandleMove ( 
	player As GamePlayer,
	fromSlot As UShort,
	toSlot As UShort
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool CanHandleMove(
	GamePlayer^ player, 
	unsigned short fromSlot, 
	unsigned short toSlot
)
```

**F#**<br />
``` F#
abstract CanHandleMove : 
        player : GamePlayer * 
        fromSlot : uint16 * 
        toSlot : uint16 -> bool 
override CanHandleMove : 
        player : GamePlayer * 
        fromSlot : uint16 * 
        toSlot : uint16 -> bool 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.GameVault.CanHandleMove(DOL.GS.GamePlayer,System.UInt16,System.UInt16)"\]</dd><dt>fromSlot</dt><dd>Type: System.UInt16<br />\[Missing <param name="fromSlot"/> documentation for "M:DOL.GS.GameVault.CanHandleMove(DOL.GS.GamePlayer,System.UInt16,System.UInt16)"\]</dd><dt>toSlot</dt><dd>Type: System.UInt16<br />\[Missing <param name="toSlot"/> documentation for "M:DOL.GS.GameVault.CanHandleMove(DOL.GS.GamePlayer,System.UInt16,System.UInt16)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.GameVault.CanHandleMove(DOL.GS.GamePlayer,System.UInt16,System.UInt16)"\]

#### Implements
<a href="M_DOL_GS_IGameInventoryObject_CanHandleMove">IGameInventoryObject.CanHandleMove(GamePlayer, UInt16, UInt16)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_GameVault">GameVault Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />