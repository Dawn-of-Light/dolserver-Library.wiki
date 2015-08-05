# GameInventoryObjectExtensions.CanHandleRequest Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameInventoryObjectExtensions.CanHandleRequest(DOL.GS.IGameInventoryObject,DOL.GS.GamePlayer,System.UInt16,System.UInt16)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static bool CanHandleRequest(
	this IGameInventoryObject thisObject,
	GamePlayer player,
	ushort fromClientSlot,
	ushort toClientSlot
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function CanHandleRequest ( 
	thisObject As IGameInventoryObject,
	player As GamePlayer,
	fromClientSlot As UShort,
	toClientSlot As UShort
) As Boolean
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static bool CanHandleRequest(
	IGameInventoryObject^ thisObject, 
	GamePlayer^ player, 
	unsigned short fromClientSlot, 
	unsigned short toClientSlot
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member CanHandleRequest : 
        thisObject : IGameInventoryObject * 
        player : GamePlayer * 
        fromClientSlot : uint16 * 
        toClientSlot : uint16 -> bool 

```


#### Parameters
&nbsp;<dl><dt>thisObject</dt><dd>Type: <a href="T_DOL_GS_IGameInventoryObject">DOL.GS.IGameInventoryObject</a><br />\[Missing <param name="thisObject"/> documentation for "M:DOL.GS.GameInventoryObjectExtensions.CanHandleRequest(DOL.GS.IGameInventoryObject,DOL.GS.GamePlayer,System.UInt16,System.UInt16)"\]</dd><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.GameInventoryObjectExtensions.CanHandleRequest(DOL.GS.IGameInventoryObject,DOL.GS.GamePlayer,System.UInt16,System.UInt16)"\]</dd><dt>fromClientSlot</dt><dd>Type: System.UInt16<br />\[Missing <param name="fromClientSlot"/> documentation for "M:DOL.GS.GameInventoryObjectExtensions.CanHandleRequest(DOL.GS.IGameInventoryObject,DOL.GS.GamePlayer,System.UInt16,System.UInt16)"\]</dd><dt>toClientSlot</dt><dd>Type: System.UInt16<br />\[Missing <param name="toClientSlot"/> documentation for "M:DOL.GS.GameInventoryObjectExtensions.CanHandleRequest(DOL.GS.IGameInventoryObject,DOL.GS.GamePlayer,System.UInt16,System.UInt16)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.GameInventoryObjectExtensions.CanHandleRequest(DOL.GS.IGameInventoryObject,DOL.GS.GamePlayer,System.UInt16,System.UInt16)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_DOL_GS_IGameInventoryObject">IGameInventoryObject</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_GameInventoryObjectExtensions">GameInventoryObjectExtensions Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />