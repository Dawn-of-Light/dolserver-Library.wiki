# MakeLeaderCommandHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.Commands.MakeLeaderCommandHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.Commands.MakeLeaderCommandHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Commands">DOL.GS.Commands</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[CmdAttribute("&makeleader", ePrivLevel.Player, "Set a new group leader (can be used by current leader).", 
	new string[] { ... })]
public class MakeLeaderCommandHandler : ICommandHandler
```

**VB**<br />
``` VB
<CmdAttribute("&makeleader", ePrivLevel.Player, "Set a new group leader (can be used by current leader).", 
	New String() { ... })>
Public Class MakeLeaderCommandHandler
	Implements ICommandHandler
```

**C++**<br />
``` C++
[CmdAttribute(L"&makeleader", ePrivLevel::Player, L"Set a new group leader (can be used by current leader).", 
	__gc new array<String^>^ { ... })]
public ref class MakeLeaderCommandHandler : ICommandHandler
```

**F#**<br />
``` F#
[<CmdAttribute("&makeleader", ePrivLevel.Player, "Set a new group leader (can be used by current leader).", 
	new string[] { ... })>]
type MakeLeaderCommandHandler =  
    class
        interface ICommandHandler
    end
```

The MakeLeaderCommandHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_MakeLeaderCommandHandler__ctor">MakeLeaderCommandHandler</a></td><td>
Initializes a new instance of the MakeLeaderCommandHandler class</td></tr></table>&nbsp;
<a href="#makeleadercommandhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_MakeLeaderCommandHandler_OnCommand">OnCommand</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#makeleadercommandhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Commands">DOL.GS.Commands Namespace</a><br />