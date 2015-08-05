# Properties.NPC_MIN_RESPAWN_INTERVAL Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.NPC_MIN_RESPAWN_INTERVAL"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("npc", "npc_min_respawn_interval", "Minimum respawn time, in minutes, for npc's without a set respawninterval", 
	5)]
public static int NPC_MIN_RESPAWN_INTERVAL
```

**VB**<br />
``` VB
<ServerPropertyAttribute("npc", "npc_min_respawn_interval", "Minimum respawn time, in minutes, for npc's without a set respawninterval", 
	5)>
Public Shared NPC_MIN_RESPAWN_INTERVAL As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"npc", L"npc_min_respawn_interval", L"Minimum respawn time, in minutes, for npc's without a set respawninterval", 
	5)]
static int NPC_MIN_RESPAWN_INTERVAL
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("npc", "npc_min_respawn_interval", "Minimum respawn time, in minutes, for npc's without a set respawninterval", 
	5)>]
static val mutable NPC_MIN_RESPAWN_INTERVAL: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />