# Properties.ALLOW_AUTO_ACCOUNT_CREATION Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.ALLOW_AUTO_ACCOUNT_CREATION"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("account", "allow_auto_account_creation", "Allow auto-account creation  This is also set in serverconfig.xml and must be enabled for this property to work.", 
	true)]
public static bool ALLOW_AUTO_ACCOUNT_CREATION
```

**VB**<br />
``` VB
<ServerPropertyAttribute("account", "allow_auto_account_creation", "Allow auto-account creation  This is also set in serverconfig.xml and must be enabled for this property to work.", 
	true)>
Public Shared ALLOW_AUTO_ACCOUNT_CREATION As Boolean
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"account", L"allow_auto_account_creation", L"Allow auto-account creation  This is also set in serverconfig.xml and must be enabled for this property to work.", 
	true)]
static bool ALLOW_AUTO_ACCOUNT_CREATION
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("account", "allow_auto_account_creation", "Allow auto-account creation  This is also set in serverconfig.xml and must be enabled for this property to work.", 
	true)>]
static val mutable ALLOW_AUTO_ACCOUNT_CREATION: bool
```


#### Field Value
Type: Boolean

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />