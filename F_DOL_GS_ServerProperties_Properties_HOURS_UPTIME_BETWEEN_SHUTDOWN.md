# Properties.HOURS_UPTIME_BETWEEN_SHUTDOWN Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.HOURS_UPTIME_BETWEEN_SHUTDOWN"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("system", "hours_uptime_between_shutdown", "Hours between a scheduled server shutdown (-1 = no scheduled restart)", 
	-1)]
public static int HOURS_UPTIME_BETWEEN_SHUTDOWN
```

**VB**<br />
``` VB
<ServerPropertyAttribute("system", "hours_uptime_between_shutdown", "Hours between a scheduled server shutdown (-1 = no scheduled restart)", 
	-1)>
Public Shared HOURS_UPTIME_BETWEEN_SHUTDOWN As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"system", L"hours_uptime_between_shutdown", L"Hours between a scheduled server shutdown (-1 = no scheduled restart)", 
	-1)]
static int HOURS_UPTIME_BETWEEN_SHUTDOWN
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("system", "hours_uptime_between_shutdown", "Hours between a scheduled server shutdown (-1 = no scheduled restart)", 
	-1)>]
static val mutable HOURS_UPTIME_BETWEEN_SHUTDOWN: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />