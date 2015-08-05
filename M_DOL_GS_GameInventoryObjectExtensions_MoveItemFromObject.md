# GameInventoryObjectExtensions.MoveItemFromObject Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameInventoryObjectExtensions.MoveItemFromObject(DOL.GS.IGameInventoryObject,DOL.GS.GamePlayer,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static IDictionary<int, InventoryItem> MoveItemFromObject(
	this IGameInventoryObject thisObject,
	GamePlayer player,
	eInventorySlot fromClientSlot,
	eInventorySlot toClientSlot
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function MoveItemFromObject ( 
	thisObject As IGameInventoryObject,
	player As GamePlayer,
	fromClientSlot As eInventorySlot,
	toClientSlot As eInventorySlot
) As IDictionary(Of Integer, InventoryItem)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IDictionary<int, InventoryItem^>^ MoveItemFromObject(
	IGameInventoryObject^ thisObject, 
	GamePlayer^ player, 
	eInventorySlot fromClientSlot, 
	eInventorySlot toClientSlot
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member MoveItemFromObject : 
        thisObject : IGameInventoryObject * 
        player : GamePlayer * 
        fromClientSlot : eInventorySlot * 
        toClientSlot : eInventorySlot -> IDictionary<int, InventoryItem> 

```


#### Parameters
&nbsp;<dl><dt>thisObject</dt><dd>Type: <a href="T_DOL_GS_IGameInventoryObject">DOL.GS.IGameInventoryObject</a><br />\[Missing <param name="thisObject"/> documentation for "M:DOL.GS.GameInventoryObjectExtensions.MoveItemFromObject(DOL.GS.IGameInventoryObject,DOL.GS.GamePlayer,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.GameInventoryObjectExtensions.MoveItemFromObject(DOL.GS.IGameInventoryObject,DOL.GS.GamePlayer,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd><dt>fromClientSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="fromClientSlot"/> documentation for "M:DOL.GS.GameInventoryObjectExtensions.MoveItemFromObject(DOL.GS.IGameInventoryObject,DOL.GS.GamePlayer,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd><dt>toClientSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="toClientSlot"/> documentation for "M:DOL.GS.GameInventoryObjectExtensions.MoveItemFromObject(DOL.GS.IGameInventoryObject,DOL.GS.GamePlayer,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]</dd></dl>

#### Return Value
Type: IDictionary(Int32, <a href="T_DOL_Database_InventoryItem">InventoryItem</a>)<br />\[Missing <returns> documentation for "M:DOL.GS.GameInventoryObjectExtensions.MoveItemFromObject(DOL.GS.IGameInventoryObject,DOL.GS.GamePlayer,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_DOL_GS_IGameInventoryObject">IGameInventoryObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_GameInventoryObjectExtensions">GameInventoryObjectExtensions Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />