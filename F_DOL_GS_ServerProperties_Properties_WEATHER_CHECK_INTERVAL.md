# Properties.WEATHER_CHECK_INTERVAL Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.WEATHER_CHECK_INTERVAL"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "weather_check_interval", "How often (milliseconds) will weather be checked for a chance to start a storm.", 
	300000)]
public static int WEATHER_CHECK_INTERVAL
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "weather_check_interval", "How often (milliseconds) will weather be checked for a chance to start a storm.", 
	300000)>
Public Shared WEATHER_CHECK_INTERVAL As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"weather_check_interval", L"How often (milliseconds) will weather be checked for a chance to start a storm.", 
	300000)]
static int WEATHER_CHECK_INTERVAL
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "weather_check_interval", "How often (milliseconds) will weather be checked for a chance to start a storm.", 
	300000)>]
static val mutable WEATHER_CHECK_INTERVAL: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />