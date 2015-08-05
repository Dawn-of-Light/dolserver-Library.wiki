# Properties.SPEEDHACK_TOLERANCE Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.SPEEDHACK_TOLERANCE"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("system", "speedhack_tolerance", "Number of times speed hack detected before banning.  Multiples of 5 (20, 25, 30, etc)", 
	20)]
public static int SPEEDHACK_TOLERANCE
```

**VB**<br />
``` VB
<ServerPropertyAttribute("system", "speedhack_tolerance", "Number of times speed hack detected before banning.  Multiples of 5 (20, 25, 30, etc)", 
	20)>
Public Shared SPEEDHACK_TOLERANCE As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"system", L"speedhack_tolerance", L"Number of times speed hack detected before banning.  Multiples of 5 (20, 25, 30, etc)", 
	20)]
static int SPEEDHACK_TOLERANCE
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("system", "speedhack_tolerance", "Number of times speed hack detected before banning.  Multiples of 5 (20, 25, 30, etc)", 
	20)>]
static val mutable SPEEDHACK_TOLERANCE: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />