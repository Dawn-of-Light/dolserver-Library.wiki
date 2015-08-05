# Properties.CLIENT_VERSION_MAX Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.CLIENT_VERSION_MAX"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("system", "client_version_max", "Maximum Client Version - Edit this to change which client version at the most have to be used: -1 = any, 1.80 = 180", 
	-1)]
public static int CLIENT_VERSION_MAX
```

**VB**<br />
``` VB
<ServerPropertyAttribute("system", "client_version_max", "Maximum Client Version - Edit this to change which client version at the most have to be used: -1 = any, 1.80 = 180", 
	-1)>
Public Shared CLIENT_VERSION_MAX As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"system", L"client_version_max", L"Maximum Client Version - Edit this to change which client version at the most have to be used: -1 = any, 1.80 = 180", 
	-1)]
static int CLIENT_VERSION_MAX
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("system", "client_version_max", "Maximum Client Version - Edit this to change which client version at the most have to be used: -1 = any, 1.80 = 180", 
	-1)>]
static val mutable CLIENT_VERSION_MAX: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />