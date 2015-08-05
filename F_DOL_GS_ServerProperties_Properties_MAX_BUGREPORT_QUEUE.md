# Properties.MAX_BUGREPORT_QUEUE Field
 

\[Missing <summary> documentation for "F:DOL.GS.ServerProperties.Properties.MAX_BUGREPORT_QUEUE"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[ServerPropertyAttribute("system", "max_bugreport_queue", "Maximum number of bug reports allowed in queue.  0 to disabled max check", 
	100)]
public static int MAX_BUGREPORT_QUEUE
```

**VB**<br />
``` VB
<ServerPropertyAttribute("system", "max_bugreport_queue", "Maximum number of bug reports allowed in queue.  0 to disabled max check", 
	100)>
Public Shared MAX_BUGREPORT_QUEUE As Integer
```

**C++**<br />
``` C++
public:
[ServerPropertyAttribute(L"system", L"max_bugreport_queue", L"Maximum number of bug reports allowed in queue.  0 to disabled max check", 
	100)]
static int MAX_BUGREPORT_QUEUE
```

**F#**<br />
``` F#
[<ServerPropertyAttribute("system", "max_bugreport_queue", "Maximum number of bug reports allowed in queue.  0 to disabled max check", 
	100)>]
static val mutable MAX_BUGREPORT_QUEUE: int
```


#### Field Value
Type: Int32

## See Also


#### Reference
<a href="T_DOL_GS_ServerProperties_Properties">Properties Class</a><br /><a href="N_DOL_GS_ServerProperties">DOL.GS.ServerProperties Namespace</a><br />