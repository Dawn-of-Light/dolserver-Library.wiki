# Properties.CL_XP_RATE Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.CL_XP_RATE"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("rates", "cl_xp_rate", "The Champion Level Experience Points Rate Modifier - Edit this to change the rate at which you gain CL experience points e.g 1.5 is 50% more 2.0 is twice the amount (100%) 0.5 is half the amount (50%)", 
	1)]
public static double CL_XP_RATE
```

**VB**<br />
``` VB
<ServerPropertyAttribute("rates", "cl_xp_rate", "The Champion Level Experience Points Rate Modifier - Edit this to change the rate at which you gain CL experience points e.g 1.5 is 50% more 2.0 is twice the amount (100%) 0.5 is half the amount (50%)", 
	1)>
Public Shared CL_XP_RATE As Double
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"rates", L"cl_xp_rate", L"The Champion Level Experience Points Rate Modifier - Edit this to change the rate at which you gain CL experience points e.g 1.5 is 50% more 2.0 is twice the amount (100%) 0.5 is half the amount (50%)", 
	1)]
static double CL_XP_RATE
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("rates", "cl_xp_rate", "The Champion Level Experience Points Rate Modifier - Edit this to change the rate at which you gain CL experience points e.g 1.5 is 50% more 2.0 is twice the amount (100%) 0.5 is half the amount (50%)", 
	1)>]
static val mutable CL_XP_RATE: float
```


#### Field Value
Type: Double

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />