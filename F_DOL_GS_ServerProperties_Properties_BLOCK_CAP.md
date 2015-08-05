# Properties.BLOCK_CAP Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.BLOCK_CAP"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("rates", "block_cap", "Block Rate Cap Modifier - Edit this to change the highest possible block rate against an enemy (Hard Cap) in game e.g .60 = 60%", 
	0,6)]
public static double BLOCK_CAP
```

**VB**<br />
``` VB
<ServerPropertyAttribute("rates", "block_cap", "Block Rate Cap Modifier - Edit this to change the highest possible block rate against an enemy (Hard Cap) in game e.g .60 = 60%", 
	0,6)>
Public Shared BLOCK_CAP As Double
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"rates", L"block_cap", L"Block Rate Cap Modifier - Edit this to change the highest possible block rate against an enemy (Hard Cap) in game e.g .60 = 60%", 
	0,6)]
static double BLOCK_CAP
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("rates", "block_cap", "Block Rate Cap Modifier - Edit this to change the highest possible block rate against an enemy (Hard Cap) in game e.g .60 = 60%", 
	0,6)>]
static val mutable BLOCK_CAP: float
```


#### Field Value
Type: Double

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />