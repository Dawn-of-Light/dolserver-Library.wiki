# CmdAttribute Constructor (String, String[], ePrivLevel, String, String[])
 

Initializes a new instance of the <a href="T_DOL_GS_CmdAttribute">CmdAttribute</a> class

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public CmdAttribute(
	string cmd,
	string[] alias,
	ePrivLevel lvl,
	string desc,
	params string[] usage
)
```

**VB**<br />
``` VB
Public Sub New ( 
	cmd As String,
	alias As String(),
	lvl As ePrivLevel,
	desc As String,
	ParamArray usage As String()
)
```

**C++**<br />
``` C++
public:
CmdAttribute(
	String^ cmd, 
	array<String^>^ alias, 
	ePrivLevel lvl, 
	String^ desc, 
	... array<String^>^ usage
)
```

**F#**<br />
``` F#
new : 
        cmd : string * 
        alias : string[] * 
        lvl : ePrivLevel * 
        desc : string * 
        usage : string[] -> CmdAttribute
```


#### Parameters
&nbsp;<dl><dt>cmd</dt><dd>Type: System.String<br />\[Missing <param name="cmd"/> documentation for "M:DOL.GS.CmdAttribute.#ctor(System.String,System.String[],DOL.GS.ePrivLevel,System.String,System.String[])"\]</dd><dt>alias</dt><dd>Type: System.String[]<br />\[Missing <param name="alias"/> documentation for "M:DOL.GS.CmdAttribute.#ctor(System.String,System.String[],DOL.GS.ePrivLevel,System.String,System.String[])"\]</dd><dt>lvl</dt><dd>Type: <a href="T_DOL_GS_ePrivLevel">DOL.GS.ePrivLevel</a><br />\[Missing <param name="lvl"/> documentation for "M:DOL.GS.CmdAttribute.#ctor(System.String,System.String[],DOL.GS.ePrivLevel,System.String,System.String[])"\]</dd><dt>desc</dt><dd>Type: System.String<br />\[Missing <param name="desc"/> documentation for "M:DOL.GS.CmdAttribute.#ctor(System.String,System.String[],DOL.GS.ePrivLevel,System.String,System.String[])"\]</dd><dt>usage</dt><dd>Type: System.String[]<br />\[Missing <param name="usage"/> documentation for "M:DOL.GS.CmdAttribute.#ctor(System.String,System.String[],DOL.GS.ePrivLevel,System.String,System.String[])"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_CmdAttribute">CmdAttribute Class</a><br /><a href="Overload_DOL_GS_CmdAttribute__ctor">CmdAttribute Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />