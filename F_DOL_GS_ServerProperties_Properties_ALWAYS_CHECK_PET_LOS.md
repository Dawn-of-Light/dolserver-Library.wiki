# Properties.ALWAYS_CHECK_PET_LOS Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.ALWAYS_CHECK_PET_LOS"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "always_check_pet_los", "Should we perform LOS checks between controlled NPC's and players?", 
	false)]
public static bool ALWAYS_CHECK_PET_LOS
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "always_check_pet_los", "Should we perform LOS checks between controlled NPC's and players?", 
	false)>
Public Shared ALWAYS_CHECK_PET_LOS As Boolean
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"always_check_pet_los", L"Should we perform LOS checks between controlled NPC's and players?", 
	false)]
static bool ALWAYS_CHECK_PET_LOS
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "always_check_pet_los", "Should we perform LOS checks between controlled NPC's and players?", 
	false)>]
static val mutable ALWAYS_CHECK_PET_LOS: bool
```


#### Field Value
Type: Boolean

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />