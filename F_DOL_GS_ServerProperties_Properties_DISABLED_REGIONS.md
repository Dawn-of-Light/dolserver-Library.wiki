# Properties.DISABLED_REGIONS Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.DISABLED_REGIONS"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "disabled_regions", "Serialized list of disabled region IDs, separated by semi-colon or a range with a dash (ie 1-5;7;9)", 
	"")]
public static string DISABLED_REGIONS
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "disabled_regions", "Serialized list of disabled region IDs, separated by semi-colon or a range with a dash (ie 1-5;7;9)", 
	"")>
Public Shared DISABLED_REGIONS As String
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"disabled_regions", L"Serialized list of disabled region IDs, separated by semi-colon or a range with a dash (ie 1-5;7;9)", 
	L"")]
static String^ DISABLED_REGIONS
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "disabled_regions", "Serialized list of disabled region IDs, separated by semi-colon or a range with a dash (ie 1-5;7;9)", 
	"")>]
static val mutable DISABLED_REGIONS: string
```


#### Field Value
Type: String

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />