# BlinkCommandHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.Commands.BlinkCommandHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.Commands.BlinkCommandHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Commands">DOL.GS.Commands</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[CmdAttribute("&blink", ePrivLevel.GM, "Makes the specified UI Part of your target or yourself blinking.", 
	new string[] { ... })]
public class BlinkCommandHandler : ICommandHandler
```

**VB**<br />
``` VB
<CmdAttribute("&blink", ePrivLevel.GM, "Makes the specified UI Part of your target or yourself blinking.", 
	New String() { ... })>
Public Class BlinkCommandHandler
	Implements ICommandHandler
```

**C++**<br />
``` C++
[CmdAttribute(L"&blink", ePrivLevel::GM, L"Makes the specified UI Part of your target or yourself blinking.", 
	__gc new array<String^>^ { ... })]
public ref class BlinkCommandHandler : ICommandHandler
```

**F#**<br />
``` F#
[<CmdAttribute("&blink", ePrivLevel.GM, "Makes the specified UI Part of your target or yourself blinking.", 
	new string[] { ... })>]
type BlinkCommandHandler =  
    class
        interface ICommandHandler
    end
```

The BlinkCommandHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_BlinkCommandHandler__ctor">BlinkCommandHandler</a></td><td>
Initializes a new instance of the BlinkCommandHandler class</td></tr></table>&nbsp;
<a href="#blinkcommandhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_BlinkCommandHandler_OnCommand">OnCommand</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_BlinkCommandHandler_Usage">Usage</a></td><td /></tr></table>&nbsp;
<a href="#blinkcommandhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Commands">DOL.GS.Commands Namespace</a><br />