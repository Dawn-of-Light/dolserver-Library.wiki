# PacketLib168.SendQuestAbortCommand Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendQuestAbortCommand(DOL.GS.GameNPC,System.UInt16,System.String)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void SendQuestAbortCommand(
	GameNPC abortingNPC,
	ushort questid,
	string abortMessage
)
```

**VB**<br />
``` VB
Public Overridable Sub SendQuestAbortCommand ( 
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
)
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
&nbsp;<dl><dt>abortingNPC</dt><dd>Type: <a href="T_DOL_GS_GameNPC">DOL.GS.GameNPC</a><br />\[Missing <param name="abortingNPC"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendQuestAbortCommand(DOL.GS.GameNPC,System.UInt16,System.String)"\]</dd><dt>questid</dt><dd>Type: System.UInt16<br />\[Missing <param name="questid"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendQuestAbortCommand(DOL.GS.GameNPC,System.UInt16,System.String)"\]</dd><dt>abortMessage</dt><dd>Type: System.String<br />\[Missing <param name="abortMessage"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendQuestAbortCommand(DOL.GS.GameNPC,System.UInt16,System.String)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendQuestAbortCommand">IPacketLib.SendQuestAbortCommand(GameNPC, UInt16, String)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib168">PacketLib168 Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />