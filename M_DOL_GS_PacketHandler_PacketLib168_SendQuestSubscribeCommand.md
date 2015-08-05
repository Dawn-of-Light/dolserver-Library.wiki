# PacketLib168.SendQuestSubscribeCommand Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendQuestSubscribeCommand(DOL.GS.GameNPC,System.UInt16,System.String)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void SendQuestSubscribeCommand(
	GameNPC invitingNPC,
	ushort questid,
	string inviteMessage
)
```

**VB**<br />
``` VB
Public Overridable Sub SendQuestSubscribeCommand ( 
	invitingNPC As GameNPC,
	questid As UShort,
	inviteMessage As String
)
```

**C++**<br />
``` C++
public:
virtual void SendQuestSubscribeCommand(
	GameNPC^ invitingNPC, 
	unsigned short questid, 
	String^ inviteMessage
)
```

**F#**<br />
``` F#
abstract SendQuestSubscribeCommand : 
        invitingNPC : GameNPC * 
        questid : uint16 * 
        inviteMessage : string -> unit 
override SendQuestSubscribeCommand : 
        invitingNPC : GameNPC * 
        questid : uint16 * 
        inviteMessage : string -> unit 
```


#### Parameters
&nbsp;<dl><dt>invitingNPC</dt><dd>Type: <a href="T_DOL_GS_GameNPC">DOL.GS.GameNPC</a><br />\[Missing <param name="invitingNPC"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendQuestSubscribeCommand(DOL.GS.GameNPC,System.UInt16,System.String)"\]</dd><dt>questid</dt><dd>Type: System.UInt16<br />\[Missing <param name="questid"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendQuestSubscribeCommand(DOL.GS.GameNPC,System.UInt16,System.String)"\]</dd><dt>inviteMessage</dt><dd>Type: System.String<br />\[Missing <param name="inviteMessage"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendQuestSubscribeCommand(DOL.GS.GameNPC,System.UInt16,System.String)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendQuestSubscribeCommand">IPacketLib.SendQuestSubscribeCommand(GameNPC, UInt16, String)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib168">PacketLib168 Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />