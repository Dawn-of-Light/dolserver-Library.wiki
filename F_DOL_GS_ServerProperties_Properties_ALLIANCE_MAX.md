# Properties.ALLIANCE_MAX Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.ALLIANCE_MAX"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("guild", "alliance_max", "Max Guilds In Alliance - Edit this to change the maximum number of guilds in an alliance -1 = unlimited, 0=disable alliances", 
	-1)]
public static int ALLIANCE_MAX
```

**VB**<br />
``` VB
<ServerPropertyAttribute("guild", "alliance_max", "Max Guilds In Alliance - Edit this to change the maximum number of guilds in an alliance -1 = unlimited, 0=disable alliances", 
	-1)>
Public Shared ALLIANCE_MAX As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"guild", L"alliance_max", L"Max Guilds In Alliance - Edit this to change the maximum number of guilds in an alliance -1 = unlimited, 0=disable alliances", 
	-1)]
static int ALLIANCE_MAX
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("guild", "alliance_max", "Max Guilds In Alliance - Edit this to change the maximum number of guilds in an alliance -1 = unlimited, 0=disable alliances", 
	-1)>]
static val mutable ALLIANCE_MAX: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />