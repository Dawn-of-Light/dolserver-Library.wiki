# Properties.TIME_BETWEEN_ACCOUNT_CREATION_SAMEIP Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.TIME_BETWEEN_ACCOUNT_CREATION_SAMEIP"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("account", "time_between_account_creation_sameip", 
	"The time in minutes between accounts creation from the same ip after 2 creations.", 
	15)]
public static int TIME_BETWEEN_ACCOUNT_CREATION_SAMEIP
```

**VB**<br />
``` VB
<ServerPropertyAttribute("account", "time_between_account_creation_sameip", 
	"The time in minutes between accounts creation from the same ip after 2 creations.", 
	15)>
Public Shared TIME_BETWEEN_ACCOUNT_CREATION_SAMEIP As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"account", L"time_between_account_creation_sameip", 
	L"The time in minutes between accounts creation from the same ip after 2 creations.", 
	15)]
static int TIME_BETWEEN_ACCOUNT_CREATION_SAMEIP
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("account", "time_between_account_creation_sameip", 
	"The time in minutes between accounts creation from the same ip after 2 creations.", 
	15)>]
static val mutable TIME_BETWEEN_ACCOUNT_CREATION_SAMEIP: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />