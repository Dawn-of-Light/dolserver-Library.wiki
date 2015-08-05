# DropmrCommandHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.Commands.DropmrCommandHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.Commands.DropmrCommandHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Commands">DOL.GS.Commands</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[CmdAttribute("&dropmr", ePrivLevel.Player, "Drops the Minotaurrelic.", 
	new string[] { ... })]
public class DropmrCommandHandler : ICommandHandler
```

**VB**<br />
``` VB
<CmdAttribute("&dropmr", ePrivLevel.Player, "Drops the Minotaurrelic.", 
	New String() { ... })>
Public Class DropmrCommandHandler
	Implements ICommandHandler
```

**C++**<br />
``` C++
[CmdAttribute(L"&dropmr", ePrivLevel::Player, L"Drops the Minotaurrelic.", 
	__gc new array<String^>^ { ... })]
public ref class DropmrCommandHandler : ICommandHandler
```

**F#**<br />
``` F#
[<CmdAttribute("&dropmr", ePrivLevel.Player, "Drops the Minotaurrelic.", 
	new string[] { ... })>]
type DropmrCommandHandler =  
    class
        interface ICommandHandler
    end
```

The DropmrCommandHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_DropmrCommandHandler__ctor">DropmrCommandHandler</a></td><td>
Initializes a new instance of the DropmrCommandHandler class</td></tr></table>&nbsp;
<a href="#dropmrcommandhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_DropmrCommandHandler_OnCommand">OnCommand</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#dropmrcommandhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Commands">DOL.GS.Commands Namespace</a><br />