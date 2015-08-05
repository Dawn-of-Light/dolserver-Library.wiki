# Properties.LOSMGR_QUERY_TIMEOUT Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.LOSMGR_QUERY_TIMEOUT"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("world", "losmgr_query_timeout", "Timeout (in milliseconds) until Line of Sight (LoS) Manager tries to resend a LoS check, -1 to disable (don't get under 100ms except for Local Network).", 
	300)]
public static int LOSMGR_QUERY_TIMEOUT
```

**VB**<br />
``` VB
<ServerPropertyAttribute("world", "losmgr_query_timeout", "Timeout (in milliseconds) until Line of Sight (LoS) Manager tries to resend a LoS check, -1 to disable (don't get under 100ms except for Local Network).", 
	300)>
Public Shared LOSMGR_QUERY_TIMEOUT As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"world", L"losmgr_query_timeout", L"Timeout (in milliseconds) until Line of Sight (LoS) Manager tries to resend a LoS check, -1 to disable (don't get under 100ms except for Local Network).", 
	300)]
static int LOSMGR_QUERY_TIMEOUT
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("world", "losmgr_query_timeout", "Timeout (in milliseconds) until Line of Sight (LoS) Manager tries to resend a LoS check, -1 to disable (don't get under 100ms except for Local Network).", 
	300)>]
static val mutable LOSMGR_QUERY_TIMEOUT: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />