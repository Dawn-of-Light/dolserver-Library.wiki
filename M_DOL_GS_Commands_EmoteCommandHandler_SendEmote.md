# EmoteCommandHandler.SendEmote Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Commands.EmoteCommandHandler.SendEmote(DOL.GS.GamePlayer,DOL.GS.GameObject,DOL.GS.PacketHandler.eEmote,System.String[])"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Commands">DOL.GS.Commands</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private void SendEmote(
	GamePlayer sourcePlayer,
	GameObject targetObject,
	eEmote emoteID,
	string[] emoteMessages
)
```

**VB**<br />
``` VB
Private Sub SendEmote ( 
	sourcePlayer As GamePlayer,
	targetObject As GameObject,
	emoteID As eEmote,
	emoteMessages As String()
)
```

**C++**<br />
``` C++
private:
void SendEmote(
	GamePlayer^ sourcePlayer, 
	GameObject^ targetObject, 
	eEmote emoteID, 
	array<String^>^ emoteMessages
)
```

**F#**<br />
``` F#
private member SendEmote : 
        sourcePlayer : GamePlayer * 
        targetObject : GameObject * 
        emoteID : eEmote * 
        emoteMessages : string[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>sourcePlayer</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="sourcePlayer"/> documentation for "M:DOL.GS.Commands.EmoteCommandHandler.SendEmote(DOL.GS.GamePlayer,DOL.GS.GameObject,DOL.GS.PacketHandler.eEmote,System.String[])"\]</dd><dt>targetObject</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="targetObject"/> documentation for "M:DOL.GS.Commands.EmoteCommandHandler.SendEmote(DOL.GS.GamePlayer,DOL.GS.GameObject,DOL.GS.PacketHandler.eEmote,System.String[])"\]</dd><dt>emoteID</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_eEmote">DOL.GS.PacketHandler.eEmote</a><br />\[Missing <param name="emoteID"/> documentation for "M:DOL.GS.Commands.EmoteCommandHandler.SendEmote(DOL.GS.GamePlayer,DOL.GS.GameObject,DOL.GS.PacketHandler.eEmote,System.String[])"\]</dd><dt>emoteMessages</dt><dd>Type: System.String[]<br />\[Missing <param name="emoteMessages"/> documentation for "M:DOL.GS.Commands.EmoteCommandHandler.SendEmote(DOL.GS.GamePlayer,DOL.GS.GameObject,DOL.GS.PacketHandler.eEmote,System.String[])"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Commands_EmoteCommandHandler">EmoteCommandHandler Class</a><br /><a href="N_DOL_GS_Commands">DOL.GS.Commands Namespace</a><br />