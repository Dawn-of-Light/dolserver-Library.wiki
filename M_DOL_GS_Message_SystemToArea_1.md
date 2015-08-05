# Message.SystemToArea Method (GameObject, String, eChatType, UInt16, GameObject[])
 

\[Missing <summary> documentation for "M:DOL.GS.Message.SystemToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,System.UInt16,DOL.GS.GameObject[])"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static void SystemToArea(
	GameObject centerObject,
	string message,
	eChatType chatType,
	ushort distance,
	params GameObject[] excludes
)
```

**VB**<br />
``` VB
Public Shared Sub SystemToArea ( 
	centerObject As GameObject,
	message As String,
	chatType As eChatType,
	distance As UShort,
	ParamArray excludes As GameObject()
)
```

**C++**<br />
``` C++
public:
static void SystemToArea(
	GameObject^ centerObject, 
	String^ message, 
	eChatType chatType, 
	unsigned short distance, 
	... array<GameObject^>^ excludes
)
```

**F#**<br />
``` F#
static member SystemToArea : 
        centerObject : GameObject * 
        message : string * 
        chatType : eChatType * 
        distance : uint16 * 
        excludes : GameObject[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>centerObject</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="centerObject"/> documentation for "M:DOL.GS.Message.SystemToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,System.UInt16,DOL.GS.GameObject[])"\]</dd><dt>message</dt><dd>Type: System.String<br />\[Missing <param name="message"/> documentation for "M:DOL.GS.Message.SystemToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,System.UInt16,DOL.GS.GameObject[])"\]</dd><dt>chatType</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_eChatType">DOL.GS.PacketHandler.eChatType</a><br />\[Missing <param name="chatType"/> documentation for "M:DOL.GS.Message.SystemToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,System.UInt16,DOL.GS.GameObject[])"\]</dd><dt>distance</dt><dd>Type: System.UInt16<br />\[Missing <param name="distance"/> documentation for "M:DOL.GS.Message.SystemToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,System.UInt16,DOL.GS.GameObject[])"\]</dd><dt>excludes</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a>[]<br />\[Missing <param name="excludes"/> documentation for "M:DOL.GS.Message.SystemToArea(DOL.GS.GameObject,System.String,DOL.GS.PacketHandler.eChatType,System.UInt16,DOL.GS.GameObject[])"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Message">Message Class</a><br /><a href="Overload_DOL_GS_Message_SystemToArea">SystemToArea Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />