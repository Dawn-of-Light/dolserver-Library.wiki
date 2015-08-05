# Properties.TIME_BETWEEN_ACCOUNT_CREATION Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.TIME_BETWEEN_ACCOUNT_CREATION"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("account", "time_between_account_creation", "The time in minutes between 2 accounts creation. This avoid account bombing with dynamic ip. 0 to disable", 
	0)]
public static int TIME_BETWEEN_ACCOUNT_CREATION
```

**VB**<br />
``` VB
<ServerPropertyAttribute("account", "time_between_account_creation", "The time in minutes between 2 accounts creation. This avoid account bombing with dynamic ip. 0 to disable", 
	0)>
Public Shared TIME_BETWEEN_ACCOUNT_CREATION As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"account", L"time_between_account_creation", L"The time in minutes between 2 accounts creation. This avoid account bombing with dynamic ip. 0 to disable", 
	0)]
static int TIME_BETWEEN_ACCOUNT_CREATION
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("account", "time_between_account_creation", "The time in minutes between 2 accounts creation. This avoid account bombing with dynamic ip. 0 to disable", 
	0)>]
static val mutable TIME_BETWEEN_ACCOUNT_CREATION: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />