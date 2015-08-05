# Properties.WORLD_DAY_INCREMENT Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.WORLD_DAY_INCREMENT"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "world_day_increment", "Day Increment (0 to 512, default is 24).  Larger increments make shorter days.", 
	24)]
public static uint WORLD_DAY_INCREMENT
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "world_day_increment", "Day Increment (0 to 512, default is 24).  Larger increments make shorter days.", 
	24)>
Public Shared WORLD_DAY_INCREMENT As UInteger
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"world_day_increment", L"Day Increment (0 to 512, default is 24).  Larger increments make shorter days.", 
	24)]
static unsigned int WORLD_DAY_INCREMENT
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "world_day_increment", "Day Increment (0 to 512, default is 24).  Larger increments make shorter days.", 
	24)>]
static val mutable WORLD_DAY_INCREMENT: uint32
```


#### Field Value
Type: UInt32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />