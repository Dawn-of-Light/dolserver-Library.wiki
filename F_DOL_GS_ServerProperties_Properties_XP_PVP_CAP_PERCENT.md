# Properties.XP_PVP_CAP_PERCENT Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.XP_PVP_CAP_PERCENT"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("rates", "XP_PVP_Cap_Percent", "Maximum XP a player can earn killing another player, given in percent of their level. Default is 125%", 
	125)]
public static int XP_PVP_CAP_PERCENT
```

**VB**<br />
``` VB
<ServerPropertyAttribute("rates", "XP_PVP_Cap_Percent", "Maximum XP a player can earn killing another player, given in percent of their level. Default is 125%", 
	125)>
Public Shared XP_PVP_CAP_PERCENT As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"rates", L"XP_PVP_Cap_Percent", L"Maximum XP a player can earn killing another player, given in percent of their level. Default is 125%", 
	125)]
static int XP_PVP_CAP_PERCENT
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("rates", "XP_PVP_Cap_Percent", "Maximum XP a player can earn killing another player, given in percent of their level. Default is 125%", 
	125)>]
static val mutable XP_PVP_CAP_PERCENT: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />