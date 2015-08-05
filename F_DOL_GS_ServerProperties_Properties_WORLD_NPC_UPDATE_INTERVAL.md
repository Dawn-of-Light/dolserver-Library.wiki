# Properties.WORLD_NPC_UPDATE_INTERVAL Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.WORLD_NPC_UPDATE_INTERVAL"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "world_npc_update_interval", "How often (milliseconds) will npc's broadcast updates to the clients. Minimum allowed = 1000 (1 second). 0 will disable this update.", 
	10000)]
public static uint WORLD_NPC_UPDATE_INTERVAL
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "world_npc_update_interval", "How often (milliseconds) will npc's broadcast updates to the clients. Minimum allowed = 1000 (1 second). 0 will disable this update.", 
	10000)>
Public Shared WORLD_NPC_UPDATE_INTERVAL As UInteger
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"world_npc_update_interval", L"How often (milliseconds) will npc's broadcast updates to the clients. Minimum allowed = 1000 (1 second). 0 will disable this update.", 
	10000)]
static unsigned int WORLD_NPC_UPDATE_INTERVAL
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "world_npc_update_interval", "How often (milliseconds) will npc's broadcast updates to the clients. Minimum allowed = 1000 (1 second). 0 will disable this update.", 
	10000)>]
static val mutable WORLD_NPC_UPDATE_INTERVAL: uint32
```


#### Field Value
Type: UInt32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />