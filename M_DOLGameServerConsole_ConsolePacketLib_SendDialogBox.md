# ConsolePacketLib.SendDialogBox Method 
 

\[Missing <summary> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendDialogBox(DOL.GS.PacketHandler.eDialogCode,System.UInt16,System.UInt16,System.UInt16,System.UInt16,DOL.GS.PacketHandler.eDialogType,System.Boolean,System.String)"\]

**Namespace:**&nbsp;<a href="N_DOLGameServerConsole">DOLGameServerConsole</a><br />**Assembly:**&nbsp;DOLServer (in DOLServer.exe) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public void SendDialogBox(
	eDialogCode code,
	ushort data1,
	ushort data2,
	ushort data3,
	ushort data4,
	eDialogType type,
	bool autoWarpText,
	string message
)
```

**VB**<br />
``` VB
Public Sub SendDialogBox ( 
	code As eDialogCode,
	data1 As UShort,
	data2 As UShort,
	data3 As UShort,
	data4 As UShort,
	type As eDialogType,
	autoWarpText As Boolean,
	message As String
)
```

**C++**<br />
``` C++
public:
virtual void SendDialogBox(
	eDialogCode code, 
	unsigned short data1, 
	unsigned short data2, 
	unsigned short data3, 
	unsigned short data4, 
	eDialogType type, 
	bool autoWarpText, 
	String^ message
) sealed
```

**F#**<br />
``` F#
abstract SendDialogBox : 
        code : eDialogCode * 
        data1 : uint16 * 
        data2 : uint16 * 
        data3 : uint16 * 
        data4 : uint16 * 
        type : eDialogType * 
        autoWarpText : bool * 
        message : string -> unit 
override SendDialogBox : 
        code : eDialogCode * 
        data1 : uint16 * 
        data2 : uint16 * 
        data3 : uint16 * 
        data4 : uint16 * 
        type : eDialogType * 
        autoWarpText : bool * 
        message : string -> unit 
```


#### Parameters
&nbsp;<dl><dt>code</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_eDialogCode">DOL.GS.PacketHandler.eDialogCode</a><br />\[Missing <param name="code"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendDialogBox(DOL.GS.PacketHandler.eDialogCode,System.UInt16,System.UInt16,System.UInt16,System.UInt16,DOL.GS.PacketHandler.eDialogType,System.Boolean,System.String)"\]</dd><dt>data1</dt><dd>Type: System.UInt16<br />\[Missing <param name="data1"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendDialogBox(DOL.GS.PacketHandler.eDialogCode,System.UInt16,System.UInt16,System.UInt16,System.UInt16,DOL.GS.PacketHandler.eDialogType,System.Boolean,System.String)"\]</dd><dt>data2</dt><dd>Type: System.UInt16<br />\[Missing <param name="data2"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendDialogBox(DOL.GS.PacketHandler.eDialogCode,System.UInt16,System.UInt16,System.UInt16,System.UInt16,DOL.GS.PacketHandler.eDialogType,System.Boolean,System.String)"\]</dd><dt>data3</dt><dd>Type: System.UInt16<br />\[Missing <param name="data3"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendDialogBox(DOL.GS.PacketHandler.eDialogCode,System.UInt16,System.UInt16,System.UInt16,System.UInt16,DOL.GS.PacketHandler.eDialogType,System.Boolean,System.String)"\]</dd><dt>data4</dt><dd>Type: System.UInt16<br />\[Missing <param name="data4"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendDialogBox(DOL.GS.PacketHandler.eDialogCode,System.UInt16,System.UInt16,System.UInt16,System.UInt16,DOL.GS.PacketHandler.eDialogType,System.Boolean,System.String)"\]</dd><dt>type</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_eDialogType">DOL.GS.PacketHandler.eDialogType</a><br />\[Missing <param name="type"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendDialogBox(DOL.GS.PacketHandler.eDialogCode,System.UInt16,System.UInt16,System.UInt16,System.UInt16,DOL.GS.PacketHandler.eDialogType,System.Boolean,System.String)"\]</dd><dt>autoWarpText</dt><dd>Type: System.Boolean<br />\[Missing <param name="autoWarpText"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendDialogBox(DOL.GS.PacketHandler.eDialogCode,System.UInt16,System.UInt16,System.UInt16,System.UInt16,DOL.GS.PacketHandler.eDialogType,System.Boolean,System.String)"\]</dd><dt>message</dt><dd>Type: System.String<br />\[Missing <param name="message"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendDialogBox(DOL.GS.PacketHandler.eDialogCode,System.UInt16,System.UInt16,System.UInt16,System.UInt16,DOL.GS.PacketHandler.eDialogType,System.Boolean,System.String)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendDialogBox">IPacketLib.SendDialogBox(eDialogCode, UInt16, UInt16, UInt16, UInt16, eDialogType, Boolean, String)</a><br />

## See Also


#### Reference
<a href="T_DOLGameServerConsole_ConsolePacketLib">ConsolePacketLib Class</a><br /><a href="N_DOLGameServerConsole">DOLGameServerConsole Namespace</a><br />