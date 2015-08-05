# Properties.LOSMGR_PLAYER_VS_PLAYER_CACHE_TIMEOUT Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.LOSMGR_PLAYER_VS_PLAYER_CACHE_TIMEOUT"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "losmgr_player_vs_player_cache_timeout", 
	"Set Timeout (in milliseconds) for PvP Line of Sight (LoS) Manager cache data, 0 to disable.", 
	200)]
public static int LOSMGR_PLAYER_VS_PLAYER_CACHE_TIMEOUT
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "losmgr_player_vs_player_cache_timeout", 
	"Set Timeout (in milliseconds) for PvP Line of Sight (LoS) Manager cache data, 0 to disable.", 
	200)>
Public Shared LOSMGR_PLAYER_VS_PLAYER_CACHE_TIMEOUT As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"losmgr_player_vs_player_cache_timeout", 
	L"Set Timeout (in milliseconds) for PvP Line of Sight (LoS) Manager cache data, 0 to disable.", 
	200)]
static int LOSMGR_PLAYER_VS_PLAYER_CACHE_TIMEOUT
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "losmgr_player_vs_player_cache_timeout", 
	"Set Timeout (in milliseconds) for PvP Line of Sight (LoS) Manager cache data, 0 to disable.", 
	200)>]
static val mutable LOSMGR_PLAYER_VS_PLAYER_CACHE_TIMEOUT: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />