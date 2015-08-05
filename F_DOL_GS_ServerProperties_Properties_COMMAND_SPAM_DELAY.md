# Properties.COMMAND_SPAM_DELAY Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.COMMAND_SPAM_DELAY"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("system", "command_spam_delay", "The spam delay, default 1500ms before the same command can be issued again.", 
	1500)]
public static int COMMAND_SPAM_DELAY
```

**VB**<br />
``` VB
<ServerPropertyAttribute("system", "command_spam_delay", "The spam delay, default 1500ms before the same command can be issued again.", 
	1500)>
Public Shared COMMAND_SPAM_DELAY As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"system", L"command_spam_delay", L"The spam delay, default 1500ms before the same command can be issued again.", 
	1500)]
static int COMMAND_SPAM_DELAY
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("system", "command_spam_delay", "The spam delay, default 1500ms before the same command can be issued again.", 
	1500)>]
static val mutable COMMAND_SPAM_DELAY: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />