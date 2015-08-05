# Properties.GAMENPC_FOLLOWCHECK_TIME Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.GAMENPC_FOLLOWCHECK_TIME"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("npc", "gamenpc_followcheck_time", "How often, in milliseconds, to check follow distance. Lower numbers make NPC follow closer but increase load on server.", 
	500)]
public static int GAMENPC_FOLLOWCHECK_TIME
```

**VB**<br />
``` VB
<ServerPropertyAttribute("npc", "gamenpc_followcheck_time", "How often, in milliseconds, to check follow distance. Lower numbers make NPC follow closer but increase load on server.", 
	500)>
Public Shared GAMENPC_FOLLOWCHECK_TIME As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"npc", L"gamenpc_followcheck_time", L"How often, in milliseconds, to check follow distance. Lower numbers make NPC follow closer but increase load on server.", 
	500)]
static int GAMENPC_FOLLOWCHECK_TIME
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("npc", "gamenpc_followcheck_time", "How often, in milliseconds, to check follow distance. Lower numbers make NPC follow closer but increase load on server.", 
	500)>]
static val mutable GAMENPC_FOLLOWCHECK_TIME: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />