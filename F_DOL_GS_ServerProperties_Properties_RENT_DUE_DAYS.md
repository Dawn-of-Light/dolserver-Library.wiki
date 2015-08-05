# Properties.RENT_DUE_DAYS Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.RENT_DUE_DAYS"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("housing", "rent_due_days", "How often, in days, is rent due?  0 for never, negative for testing repossession.", 
	7)]
public static int RENT_DUE_DAYS
```

**VB**<br />
``` VB
<ServerPropertyAttribute("housing", "rent_due_days", "How often, in days, is rent due?  0 for never, negative for testing repossession.", 
	7)>
Public Shared RENT_DUE_DAYS As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"housing", L"rent_due_days", L"How often, in days, is rent due?  0 for never, negative for testing repossession.", 
	7)]
static int RENT_DUE_DAYS
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("housing", "rent_due_days", "How often, in days, is rent due?  0 for never, negative for testing repossession.", 
	7)>]
static val mutable RENT_DUE_DAYS: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />