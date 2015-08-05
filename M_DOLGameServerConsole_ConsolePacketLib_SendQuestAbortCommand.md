# ConsolePacketLib.SendQuestAbortCommand Method 
 

\[Missing <summary> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendQuestAbortCommand(DOL.GS.GameNPC,System.UInt16,System.String)"\]

**Namespace:**&nbsp;<a href="N_DOLGameServerConsole">DOLGameServerConsole</a><br />**Assembly:**&nbsp;DOLServer (in DOLServer.exe) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public void SendQuestAbortCommand(
	GameNPC abortingNPC,
	ushort questid,
	string abortMessage
)
```

**VB**<br />
``` VB
Public Sub SendQuestAbortCommand ( 
	abortingNPC As GameNPC,
	questid As UShort,
	abortMessage As String
)
```

**C++**<br />
``` C++
public:
virtual void SendQuestAbortCommand(
	GameNPC^ abortingNPC, 
	unsigned short questid, 
	String^ abortMessage
) sealed
```

**F#**<br />
``` F#
abstract SendQuestAbortCommand : 
        abortingNPC : GameNPC * 
        questid : uint16 * 
        abortMessage : string -> unit 
override SendQuestAbortCommand : 
        abortingNPC : GameNPC * 
        questid : uint16 * 
        abortMessage : string -> unit 
```


#### Parameters
&nbsp;<dl><dt>abortingNPC</dt><dd>Type: <a href="T_DOL_GS_GameNPC">DOL.GS.GameNPC</a><br />\[Missing <param name="abortingNPC"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendQuestAbortCommand(DOL.GS.GameNPC,System.UInt16,System.String)"\]</dd><dt>questid</dt><dd>Type: System.UInt16<br />\[Missing <param name="questid"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendQuestAbortCommand(DOL.GS.GameNPC,System.UInt16,System.String)"\]</dd><dt>abortMessage</dt><dd>Type: System.String<br />\[Missing <param name="abortMessage"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendQuestAbortCommand(DOL.GS.GameNPC,System.UInt16,System.String)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendQuestAbortCommand">IPacketLib.SendQuestAbortCommand(GameNPC, UInt16, String)</a><br />

## See Also


#### Reference
<a href="T_DOLGameServerConsole_ConsolePacketLib">ConsolePacketLib Class</a><br /><a href="N_DOLGameServerConsole">DOLGameServerConsole Namespace</a><br />