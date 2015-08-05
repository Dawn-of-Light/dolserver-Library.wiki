# Properties.LOS_PLAYER_CHECK_FREQUENCY Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.LOS_PLAYER_CHECK_FREQUENCY"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "los_player_check_frequency", "How often are we allowed to check LOS on the same player (seconds)", 
	5)]
public static ushort LOS_PLAYER_CHECK_FREQUENCY
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "los_player_check_frequency", "How often are we allowed to check LOS on the same player (seconds)", 
	5)>
Public Shared LOS_PLAYER_CHECK_FREQUENCY As UShort
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"los_player_check_frequency", L"How often are we allowed to check LOS on the same player (seconds)", 
	5)]
static unsigned short LOS_PLAYER_CHECK_FREQUENCY
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "los_player_check_frequency", "How often are we allowed to check LOS on the same player (seconds)", 
	5)>]
static val mutable LOS_PLAYER_CHECK_FREQUENCY: uint16
```


#### Field Value
Type: UInt16

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />