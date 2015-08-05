# Properties.LOSMGR_PLAYER_CONTAMINATION_RADIUS Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.LOSMGR_PLAYER_CONTAMINATION_RADIUS"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "losmgr_players_contamination_radius", "Line of Sight (LoS) Manager will update LoS of Players in this range of the checker, should be disabled to prevent PvP abuses.", 
	0)]
public static int LOSMGR_PLAYER_CONTAMINATION_RADIUS
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "losmgr_players_contamination_radius", "Line of Sight (LoS) Manager will update LoS of Players in this range of the checker, should be disabled to prevent PvP abuses.", 
	0)>
Public Shared LOSMGR_PLAYER_CONTAMINATION_RADIUS As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"losmgr_players_contamination_radius", 
	L"Line of Sight (LoS) Manager will update LoS of Players in this range of the checker, should be disabled to prevent PvP abuses.", 
	0)]
static int LOSMGR_PLAYER_CONTAMINATION_RADIUS
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "losmgr_players_contamination_radius", 
	"Line of Sight (LoS) Manager will update LoS of Players in this range of the checker, should be disabled to prevent PvP abuses.", 
	0)>]
static val mutable LOSMGR_PLAYER_CONTAMINATION_RADIUS: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />