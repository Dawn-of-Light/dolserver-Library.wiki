# Message.MessageToArea Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Message.MessageToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,DOL.GS.PacketHandler.eChatLoc,System.UInt16,DOL.GS.GameObject[])"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static void MessageToArea(
	GameObject centerObject,
	string message,
	eChatType chatType,
	eChatLoc chatLoc,
	ushort distance,
	params GameObject[] excludes
)
```

**VB**<br />
``` VB
Public Shared Sub MessageToArea ( 
	centerObject As GameObject,
	message As String,
	chatType As eChatType,
	chatLoc As eChatLoc,
	distance As UShort,
	ParamArray excludes As GameObject()
)
```

**C++**<br />
``` C++
public:
static void MessageToArea(
	GameObject^ centerObject, 
	String^ message, 
	eChatType chatType, 
	eChatLoc chatLoc, 
	unsigned short distance, 
	... array<GameObject^>^ excludes
)
```

**F#**<br />
``` F#
static member MessageToArea : 
        centerObject : GameObject * 
        message : string * 
        chatType : eChatType * 
        chatLoc : eChatLoc * 
        distance : uint16 * 
        excludes : GameObject[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>centerObject</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="centerObject"/> documentation for "M:DOL.GS.Message.MessageToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,DOL.GS.PacketHandler.eChatLoc,System.UInt16,DOL.GS.GameObject[])"\]</dd><dt>message</dt><dd>Type: System.String<br />\[Missing <param name="message"/> documentation for "M:DOL.GS.Message.MessageToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,DOL.GS.PacketHandler.eChatLoc,System.UInt16,DOL.GS.GameObject[])"\]</dd><dt>chatType</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_eChatType">DOL.GS.PacketHandler.eChatType</a><br />\[Missing <param name="chatType"/> documentation for "M:DOL.GS.Message.MessageToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,DOL.GS.PacketHandler.eChatLoc,System.UInt16,DOL.GS.GameObject[])"\]</dd><dt>chatLoc</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_eChatLoc">DOL.GS.PacketHandler.eChatLoc</a><br />\[Missing <param name="chatLoc"/> documentation for "M:DOL.GS.Message.MessageToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,DOL.GS.PacketHandler.eChatLoc,System.UInt16,DOL.GS.GameObject[])"\]</dd><dt>distance</dt><dd>Type: System.UInt16<br />\[Missing <param name="distance"/> documentation for "M:DOL.GS.Message.MessageToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,DOL.GS.PacketHandler.eChatLoc,System.UInt16,DOL.GS.GameObject[])"\]</dd><dt>excludes</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a>[]<br />\[Missing <param name="excludes"/> documentation for "M:DOL.GS.Message.MessageToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,DOL.GS.PacketHandler.eChatLoc,System.UInt16,DOL.GS.GameObject[])"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Message">Message Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />