# ConsolePacketLib.SendExitHouse Method 
 

\[Missing <summary> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendExitHouse(DOL.GS.Housing.House,System.UInt16)"\]

**Namespace:**&nbsp;<a href="N_DOLGameServerConsole">DOLGameServerConsole</a><br />**Assembly:**&nbsp;DOLServer (in DOLServer.exe) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public void SendExitHouse(
	House house,
	ushort unknown = 0
)
```

**VB**<br />
``` VB
Public Sub SendExitHouse ( 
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
) sealed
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
&nbsp;<dl><dt>house</dt><dd>Type: <a href="T_DOL_GS_Housing_House">DOL.GS.Housing.House</a><br />\[Missing <param name="house"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendExitHouse(DOL.GS.Housing.House,System.UInt16)"\]</dd><dt>unknown (Optional)</dt><dd>Type: System.UInt16<br />\[Missing <param name="unknown"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendExitHouse(DOL.GS.Housing.House,System.UInt16)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendExitHouse">IPacketLib.SendExitHouse(House, UInt16)</a><br />

## See Also


#### Reference
<a href="T_DOLGameServerConsole_ConsolePacketLib">ConsolePacketLib Class</a><br /><a href="N_DOLGameServerConsole">DOLGameServerConsole Namespace</a><br />