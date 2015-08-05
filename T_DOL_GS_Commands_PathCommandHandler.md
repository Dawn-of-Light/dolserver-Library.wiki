# PathCommandHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.Commands.PathCommandHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Commands_AbstractCommandHandler">DOL.GS.Commands.AbstractCommandHandler</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Commands.PathCommandHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Commands">DOL.GS.Commands</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[CmdAttribute("&path", ePrivLevel.GM, "There are several path functions", 
	new string[] { ... })]
public class PathCommandHandler : AbstractCommandHandler, 
	ICommandHandler
```

**VB**<br />
``` VB
<CmdAttribute("&path", ePrivLevel.GM, "There are several path functions", 
	New String() { ... })>
Public Class PathCommandHandler
	Inherits AbstractCommandHandler
	Implements ICommandHandler
```

**C++**<br />
``` C++
[CmdAttribute(L"&path", ePrivLevel::GM, L"There are several path functions", 
	__gc new array<String^>^ { ... })]
public ref class PathCommandHandler : public AbstractCommandHandler, 
	ICommandHandler
```

**F#**<br />
``` F#
[<CmdAttribute("&path", ePrivLevel.GM, "There are several path functions", 
	new string[] { ... })>]
type PathCommandHandler =  
    class
        inherit AbstractCommandHandler
        interface ICommandHandler
    end
```

The PathCommandHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler__ctor">PathCommandHandler</a></td><td>
Initializes a new instance of the PathCommandHandler class</td></tr></table>&nbsp;
<a href="#pathcommandhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_CreateTempPathObject">CreateTempPathObject</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage">DisplayMessage(GameClient, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage_2">DisplayMessage(GamePlayer, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage_1">DisplayMessage(GameClient, String, Object[])</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax">DisplaySyntax(GameClient)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax_1">DisplaySyntax(GameClient, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax_2">DisplaySyntax(GameClient, String, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_IsSpammingCommand">IsSpammingCommand(GamePlayer, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_IsSpammingCommand_1">IsSpammingCommand(GamePlayer, String, Int32)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_OnCommand">OnCommand</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_PathAdd">PathAdd</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_PathAssignTaxiRoute">PathAssignTaxiRoute</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_PathCreate">PathCreate</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_PathHide">PathHide</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_PathLoad">PathLoad</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_PathSave">PathSave</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_PathSpeed">PathSpeed</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_PathStop">PathStop</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_PathTravel">PathTravel</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_PathType">PathType</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_PathCommandHandler_RemoveAllTempPathObjects">RemoveAllTempPathObjects</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#pathcommandhandler-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Commands_PathCommandHandler_TEMP_PATH_FIRST">TEMP_PATH_FIRST</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Commands_PathCommandHandler_TEMP_PATH_LAST">TEMP_PATH_LAST</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Commands_PathCommandHandler_TEMP_PATH_OBJS">TEMP_PATH_OBJS</a></td><td /></tr></table>&nbsp;
<a href="#pathcommandhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Commands">DOL.GS.Commands Namespace</a><br />