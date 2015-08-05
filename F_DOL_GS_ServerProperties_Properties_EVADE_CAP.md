# Properties.EVADE_CAP Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.EVADE_CAP"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("rates", "evade_cap", "Evade Rate Cap Modifier - Edit this to change the highest possible evade rate against an enemy (Hard Cap) in game e.g .50 = 50%", 
	0,5)]
public static double EVADE_CAP
```

**VB**<br />
``` VB
<ServerPropertyAttribute("rates", "evade_cap", "Evade Rate Cap Modifier - Edit this to change the highest possible evade rate against an enemy (Hard Cap) in game e.g .50 = 50%", 
	0,5)>
Public Shared EVADE_CAP As Double
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"rates", L"evade_cap", L"Evade Rate Cap Modifier - Edit this to change the highest possible evade rate against an enemy (Hard Cap) in game e.g .50 = 50%", 
	0,5)]
static double EVADE_CAP
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("rates", "evade_cap", "Evade Rate Cap Modifier - Edit this to change the highest possible evade rate against an enemy (Hard Cap) in game e.g .50 = 50%", 
	0,5)>]
static val mutable EVADE_CAP: float
```


#### Field Value
Type: Double

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />