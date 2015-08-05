# UnloadXMLCommandHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.DatabaseUpdate.UnloadXMLCommandHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Commands_AbstractCommandHandler">DOL.GS.Commands.AbstractCommandHandler</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.DatabaseUpdate.UnloadXMLCommandHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_DatabaseUpdate">DOL.GS.DatabaseUpdate</a><br />**Assembly:**&nbsp;GameServerScripts (in GameServerScripts.dll) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
[CmdAttribute("&unloadxmldb", ePrivLevel.Admin, "Unload your Database Tables to a local XML File Repository.", 
	new string[] { ... })]
public class UnloadXMLCommandHandler : AbstractCommandHandler, 
	ICommandHandler
```

**VB**<br />
``` VB
<CmdAttribute("&unloadxmldb", ePrivLevel.Admin, "Unload your Database Tables to a local XML File Repository.", 
	New String() { ... })>
Public Class UnloadXMLCommandHandler
	Inherits AbstractCommandHandler
	Implements ICommandHandler
```

**C++**<br />
``` C++
[CmdAttribute(L"&unloadxmldb", ePrivLevel::Admin, L"Unload your Database Tables to a local XML File Repository.", 
	__gc new array<String^>^ { ... })]
public ref class UnloadXMLCommandHandler : public AbstractCommandHandler, 
	ICommandHandler
```

**F#**<br />
``` F#
[<CmdAttribute("&unloadxmldb", ePrivLevel.Admin, "Unload your Database Tables to a local XML File Repository.", 
	new string[] { ... })>]
type UnloadXMLCommandHandler =  
    class
        inherit AbstractCommandHandler
        interface ICommandHandler
    end
```

The UnloadXMLCommandHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_DatabaseUpdate_UnloadXMLCommandHandler__cctor">UnloadXMLCommandHandler</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_DatabaseUpdate_UnloadXMLCommandHandler__ctor">UnloadXMLCommandHandler</a></td><td>
Initializes a new instance of the UnloadXMLCommandHandler class</td></tr></table>&nbsp;
<a href="#unloadxmlcommandhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage">DisplayMessage(GameClient, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage_2">DisplayMessage(GamePlayer, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage_1">DisplayMessage(GameClient, String, Object[])</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax">DisplaySyntax(GameClient)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax_1">DisplaySyntax(GameClient, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax_2">DisplaySyntax(GameClient, String, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_IsSpammingCommand">IsSpammingCommand(GamePlayer, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_IsSpammingCommand_1">IsSpammingCommand(GamePlayer, String, Int32)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_DatabaseUpdate_UnloadXMLCommandHandler_OnCommand">OnCommand</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#unloadxmlcommandhandler-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_DatabaseUpdate_UnloadXMLCommandHandler_XML_UNLOAD_DB_DIRECTORY">XML_UNLOAD_DB_DIRECTORY</a></td><td /></tr></table>&nbsp;
<a href="#unloadxmlcommandhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_DatabaseUpdate">DOL.GS.DatabaseUpdate Namespace</a><br />