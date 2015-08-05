# SpellMessagesHelper.MessageToCaster Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Spells.SpellMessagesHelper.MessageToCaster(DOL.GS.Spells.SpellHandler,DOL.GS.PacketHandler.eChatType,System.String,System.Object[])"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Spells">DOL.GS.Spells</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static void MessageToCaster(
	this SpellHandler handler,
	eChatType type,
	string format,
	params Object[] args
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub MessageToCaster ( 
	handler As SpellHandler,
	type As eChatType,
	format As String,
	ParamArray args As Object()
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static void MessageToCaster(
	SpellHandler^ handler, 
	eChatType type, 
	String^ format, 
	... array<Object^>^ args
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member MessageToCaster : 
        handler : SpellHandler * 
        type : eChatType * 
        format : string * 
        args : Object[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>handler</dt><dd>Type: <a href="T_DOL_GS_Spells_SpellHandler">DOL.GS.Spells.SpellHandler</a><br />\[Missing <param name="handler"/> documentation for "M:DOL.GS.Spells.SpellMessagesHelper.MessageToCaster(DOL.GS.Spells.SpellHandler,DOL.GS.PacketHandler.eChatType,System.String,System.Object[])"\]</dd><dt>type</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_eChatType">DOL.GS.PacketHandler.eChatType</a><br />\[Missing <param name="type"/> documentation for "M:DOL.GS.Spells.SpellMessagesHelper.MessageToCaster(DOL.GS.Spells.SpellHandler,DOL.GS.PacketHandler.eChatType,System.String,System.Object[])"\]</dd><dt>format</dt><dd>Type: System.String<br />\[Missing <param name="format"/> documentation for "M:DOL.GS.Spells.SpellMessagesHelper.MessageToCaster(DOL.GS.Spells.SpellHandler,DOL.GS.PacketHandler.eChatType,System.String,System.Object[])"\]</dd><dt>args</dt><dd>Type: System.Object[]<br />\[Missing <param name="args"/> documentation for "M:DOL.GS.Spells.SpellMessagesHelper.MessageToCaster(DOL.GS.Spells.SpellHandler,DOL.GS.PacketHandler.eChatType,System.String,System.Object[])"\]</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_DOL_GS_Spells_SpellHandler">SpellHandler</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_Spells_SpellMessagesHelper">SpellMessagesHelper Class</a><br /><a href="N_DOL_GS_Spells">DOL.GS.Spells Namespace</a><br />