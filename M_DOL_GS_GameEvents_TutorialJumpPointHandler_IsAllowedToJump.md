# TutorialJumpPointHandler.IsAllowedToJump Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameEvents.TutorialJumpPointHandler.IsAllowedToJump(DOL.Database.ZonePoint,DOL.GS.GamePlayer)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_GameEvents">DOL.GS.GameEvents</a><br />**Assembly:**&nbsp;GameServerScripts (in GameServerScripts.dll) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public bool IsAllowedToJump(
	ZonePoint targetPoint,
	GamePlayer player
)
```

**VB**<br />
``` VB
Public Function IsAllowedToJump ( 
	targetPoint As ZonePoint,
	player As GamePlayer
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsAllowedToJump(
	ZonePoint^ targetPoint, 
	GamePlayer^ player
) sealed
```

**F#**<br />
``` F#
abstract IsAllowedToJump : 
        targetPoint : ZonePoint * 
        player : GamePlayer -> bool 
override IsAllowedToJump : 
        targetPoint : ZonePoint * 
        player : GamePlayer -> bool 
```


#### Parameters
&nbsp;<dl><dt>targetPoint</dt><dd>Type: <a href="T_DOL_Database_ZonePoint">DOL.Database.ZonePoint</a><br />\[Missing <param name="targetPoint"/> documentation for "M:DOL.GS.GameEvents.TutorialJumpPointHandler.IsAllowedToJump(DOL.Database.ZonePoint,DOL.GS.GamePlayer)"\]</dd><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.GameEvents.TutorialJumpPointHandler.IsAllowedToJump(DOL.Database.ZonePoint,DOL.GS.GamePlayer)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.GameEvents.TutorialJumpPointHandler.IsAllowedToJump(DOL.Database.ZonePoint,DOL.GS.GamePlayer)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IJumpPointHandler_IsAllowedToJump">IJumpPointHandler.IsAllowedToJump(ZonePoint, GamePlayer)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_GameEvents_TutorialJumpPointHandler">TutorialJumpPointHandler Class</a><br /><a href="N_DOL_GS_GameEvents">DOL.GS.GameEvents Namespace</a><br />