# Properties.LOSMGR_PLAYER_VS_PLAYER_RANGE_THRESHOLD Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.LOSMGR_PLAYER_VS_PLAYER_RANGE_THRESHOLD"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "losmgr_player_vs_player_range_threshold", 
	"Line of Sight (LoS) Manager won't check LoS for players within this range. (Should be low to prevent abuses)", 
	32)]
public static int LOSMGR_PLAYER_VS_PLAYER_RANGE_THRESHOLD
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "losmgr_player_vs_player_range_threshold", 
	"Line of Sight (LoS) Manager won't check LoS for players within this range. (Should be low to prevent abuses)", 
	32)>
Public Shared LOSMGR_PLAYER_VS_PLAYER_RANGE_THRESHOLD As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"losmgr_player_vs_player_range_threshold", 
	L"Line of Sight (LoS) Manager won't check LoS for players within this range. (Should be low to prevent abuses)", 
	32)]
static int LOSMGR_PLAYER_VS_PLAYER_RANGE_THRESHOLD
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "losmgr_player_vs_player_range_threshold", 
	"Line of Sight (LoS) Manager won't check LoS for players within this range. (Should be low to prevent abuses)", 
	32)>]
static val mutable LOSMGR_PLAYER_VS_PLAYER_RANGE_THRESHOLD: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />