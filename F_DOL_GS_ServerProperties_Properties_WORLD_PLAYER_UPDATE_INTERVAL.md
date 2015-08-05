# Properties.WORLD_PLAYER_UPDATE_INTERVAL Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.WORLD_PLAYER_UPDATE_INTERVAL"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "world_player_update_interval", "How often (milliseconds) will players be checked for updates. Minimum allowed = 100 (100 milliseconds).", 
	300)]
public static uint WORLD_PLAYER_UPDATE_INTERVAL
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "world_player_update_interval", "How often (milliseconds) will players be checked for updates. Minimum allowed = 100 (100 milliseconds).", 
	300)>
Public Shared WORLD_PLAYER_UPDATE_INTERVAL As UInteger
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"world_player_update_interval", L"How often (milliseconds) will players be checked for updates. Minimum allowed = 100 (100 milliseconds).", 
	300)]
static unsigned int WORLD_PLAYER_UPDATE_INTERVAL
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "world_player_update_interval", "How often (milliseconds) will players be checked for updates. Minimum allowed = 100 (100 milliseconds).", 
	300)>]
static val mutable WORLD_PLAYER_UPDATE_INTERVAL: uint32
```


#### Field Value
Type: UInt32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />