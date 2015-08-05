# Properties.DISABLED_COMMANDS Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.DISABLED_COMMANDS"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("server", "disabled_commands", "Serialized list of disabled commands separated by semi-colon, example /realm;/toon;/quit", 
	"")]
public static string DISABLED_COMMANDS
```

**VB**<br />
``` VB
<ServerPropertyAttribute("server", "disabled_commands", "Serialized list of disabled commands separated by semi-colon, example /realm;/toon;/quit", 
	"")>
Public Shared DISABLED_COMMANDS As String
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"server", L"disabled_commands", L"Serialized list of disabled commands separated by semi-colon, example /realm;/toon;/quit", 
	L"")]
static String^ DISABLED_COMMANDS
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("server", "disabled_commands", "Serialized list of disabled commands separated by semi-colon, example /realm;/toon;/quit", 
	"")>]
static val mutable DISABLED_COMMANDS: string
```


#### Field Value
Type: String

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />