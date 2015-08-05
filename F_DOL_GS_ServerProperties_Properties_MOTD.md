# Properties.MOTD Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.MOTD"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("server", "motd", "The Server Message of the Day - Edit this to set what is displayed when a level 2+ character enters the game for the first time, set to "" for nothing", 
	"Welcome to a Dawn of Light server, please edit this MOTD")]
public static string MOTD
```

**VB**<br />
``` VB
<ServerPropertyAttribute("server", "motd", "The Server Message of the Day - Edit this to set what is displayed when a level 2+ character enters the game for the first time, set to "" for nothing", 
	"Welcome to a Dawn of Light server, please edit this MOTD")>
Public Shared MOTD As String
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"server", L"motd", L"The Server Message of the Day - Edit this to set what is displayed when a level 2+ character enters the game for the first time, set to "" for nothing", 
	L"Welcome to a Dawn of Light server, please edit this MOTD")]
static String^ MOTD
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("server", "motd", "The Server Message of the Day - Edit this to set what is displayed when a level 2+ character enters the game for the first time, set to "" for nothing", 
	"Welcome to a Dawn of Light server, please edit this MOTD")>]
static val mutable MOTD: string
```


#### Field Value
Type: String

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />