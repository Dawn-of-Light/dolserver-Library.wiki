# Properties.ALLOW_CUSTOMIZE_STATS_AFTER_CREATION Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.ALLOW_CUSTOMIZE_STATS_AFTER_CREATION"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("system", "allow_customize_stats_after_creation", 
	"Allow player to change their character starting stats after creation through customizing ?", 
	true)]
public static bool ALLOW_CUSTOMIZE_STATS_AFTER_CREATION
```

**VB**<br />
``` VB
<ServerPropertyAttribute("system", "allow_customize_stats_after_creation", 
	"Allow player to change their character starting stats after creation through customizing ?", 
	true)>
Public Shared ALLOW_CUSTOMIZE_STATS_AFTER_CREATION As Boolean
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"system", L"allow_customize_stats_after_creation", 
	L"Allow player to change their character starting stats after creation through customizing ?", 
	true)]
static bool ALLOW_CUSTOMIZE_STATS_AFTER_CREATION
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("system", "allow_customize_stats_after_creation", 
	"Allow player to change their character starting stats after creation through customizing ?", 
	true)>]
static val mutable ALLOW_CUSTOMIZE_STATS_AFTER_CREATION: bool
```


#### Field Value
Type: Boolean

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />