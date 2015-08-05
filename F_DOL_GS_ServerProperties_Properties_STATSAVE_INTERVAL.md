# Properties.STATSAVE_INTERVAL Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.STATSAVE_INTERVAL"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("system", "statsave_interval", "Interval between each DB Stats store in minutes. -1 for deactivated.", 
	-1)]
public static int STATSAVE_INTERVAL
```

**VB**<br />
``` VB
<ServerPropertyAttribute("system", "statsave_interval", "Interval between each DB Stats store in minutes. -1 for deactivated.", 
	-1)>
Public Shared STATSAVE_INTERVAL As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"system", L"statsave_interval", L"Interval between each DB Stats store in minutes. -1 for deactivated.", 
	-1)]
static int STATSAVE_INTERVAL
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("system", "statsave_interval", "Interval between each DB Stats store in minutes. -1 for deactivated.", 
	-1)>]
static val mutable STATSAVE_INTERVAL: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />