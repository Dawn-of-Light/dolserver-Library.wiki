# Properties.SET_DIFFICULTY_ON_EPIC_ENCOUNTERS Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.SET_DIFFICULTY_ON_EPIC_ENCOUNTERS"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "set_difficulty_on_epic_encounters", "Tune encounters taggued <Epic Encounter>. 0 means auto adaptative, others values are % of the initial difficulty (100%=initial difficulty)", 
	100)]
public static int SET_DIFFICULTY_ON_EPIC_ENCOUNTERS
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "set_difficulty_on_epic_encounters", "Tune encounters taggued <Epic Encounter>. 0 means auto adaptative, others values are % of the initial difficulty (100%=initial difficulty)", 
	100)>
Public Shared SET_DIFFICULTY_ON_EPIC_ENCOUNTERS As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"set_difficulty_on_epic_encounters", L"Tune encounters taggued <Epic Encounter>. 0 means auto adaptative, others values are % of the initial difficulty (100%=initial difficulty)", 
	100)]
static int SET_DIFFICULTY_ON_EPIC_ENCOUNTERS
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "set_difficulty_on_epic_encounters", "Tune encounters taggued <Epic Encounter>. 0 means auto adaptative, others values are % of the initial difficulty (100%=initial difficulty)", 
	100)>]
static val mutable SET_DIFFICULTY_ON_EPIC_ENCOUNTERS: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />