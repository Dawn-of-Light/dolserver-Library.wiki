# PacketLib168.SendExitHouse Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendExitHouse(DOL.GS.Housing.House,System.UInt16)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void SendExitHouse(
	House house,
	ushort unknown = 0
)
```

**VB**<br />
``` VB
Public Overridable Sub SendExitHouse ( 
	house As House,
	Optional unknown As UShort = 0
)
```

**C++**<br />
``` C++
public:
virtual void SendExitHouse(
	House^ house, 
	unsigned short unknown = 0
)
```

**F#**<br />
``` F#
abstract SendExitHouse : 
        house : House * 
        ?unknown : uint16 
(* Defaults:
        let _unknown = defaultArg unknown 0
*)
-> unit 
override SendExitHouse : 
        house : House * 
        ?unknown : uint16 
(* Defaults:
        let _unknown = defaultArg unknown 0
*)
-> unit 
```


#### Parameters
&nbsp;<dl><dt>house</dt><dd>Type: <a href="T_DOL_GS_Housing_House">DOL.GS.Housing.House</a><br />\[Missing <param name="house"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendExitHouse(DOL.GS.Housing.House,System.UInt16)"\]</dd><dt>unknown (Optional)</dt><dd>Type: System.UInt16<br />\[Missing <param name="unknown"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendExitHouse(DOL.GS.Housing.House,System.UInt16)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendExitHouse">IPacketLib.SendExitHouse(House, UInt16)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib168">PacketLib168 Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />