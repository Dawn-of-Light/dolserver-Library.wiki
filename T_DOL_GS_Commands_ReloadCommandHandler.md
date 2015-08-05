# ReloadCommandHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.Commands.ReloadCommandHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.Commands.ReloadCommandHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Commands">DOL.GS.Commands</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[CmdAttribute("&Reload", ePrivLevel.Admin, "Reload various elements", 
	new string[] { ... })]
public class ReloadCommandHandler : ICommandHandler
```

**VB**<br />
``` VB
<CmdAttribute("&Reload", ePrivLevel.Admin, "Reload various elements", 
	New String() { ... })>
Public Class ReloadCommandHandler
	Implements ICommandHandler
```

**C++**<br />
``` C++
[CmdAttribute(L"&Reload", ePrivLevel::Admin, L"Reload various elements", 
	__gc new array<String^>^ { ... })]
public ref class ReloadCommandHandler : ICommandHandler
```

**F#**<br />
``` F#
[<CmdAttribute("&Reload", ePrivLevel.Admin, "Reload various elements", 
	new string[] { ... })>]
type ReloadCommandHandler =  
    class
        interface ICommandHandler
    end
```

The ReloadCommandHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Commands_ReloadCommandHandler__cctor">ReloadCommandHandler</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_ReloadCommandHandler__ctor">ReloadCommandHandler</a></td><td>
Initializes a new instance of the ReloadCommandHandler class</td></tr></table>&nbsp;
<a href="#reloadcommandhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_ReloadCommandHandler_OnCommand">OnCommand</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_ReloadCommandHandler_ReloadMobs">ReloadMobs</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_ReloadCommandHandler_ReloadStaticItem">ReloadStaticItem</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Commands_ReloadCommandHandler_SendSystemMessageBase">SendSystemMessageBase</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Commands_ReloadCommandHandler_SendSystemMessageMob">SendSystemMessageMob</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Commands_ReloadCommandHandler_SendSystemMessageModel">SendSystemMessageModel</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Commands_ReloadCommandHandler_SendSystemMessageName">SendSystemMessageName</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Commands_ReloadCommandHandler_SendSystemMessageObject">SendSystemMessageObject</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Commands_ReloadCommandHandler_SendSystemMessageRealm">SendSystemMessageRealm</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#reloadcommandhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Commands">DOL.GS.Commands Namespace</a><br />