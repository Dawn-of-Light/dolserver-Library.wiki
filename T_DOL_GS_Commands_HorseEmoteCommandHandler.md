# HorseEmoteCommandHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.Commands.HorseEmoteCommandHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Commands_AbstractCommandHandler">DOL.GS.Commands.AbstractCommandHandler</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Commands.HorseEmoteCommandHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Commands">DOL.GS.Commands</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[CmdAttribute("&horse", ePrivLevel.Player, "Horse emotes", new string[] { ... })]
public class HorseEmoteCommandHandler : AbstractCommandHandler, 
	ICommandHandler
```

**VB**<br />
``` VB
<CmdAttribute("&horse", ePrivLevel.Player, "Horse emotes", New String() { ... })>
Public Class HorseEmoteCommandHandler
	Inherits AbstractCommandHandler
	Implements ICommandHandler
```

**C++**<br />
``` C++
[CmdAttribute(L"&horse", ePrivLevel::Player, L"Horse emotes", __gc new array<String^>^ { ... })]
public ref class HorseEmoteCommandHandler : public AbstractCommandHandler, 
	ICommandHandler
```

**F#**<br />
``` F#
[<CmdAttribute("&horse", ePrivLevel.Player, "Horse emotes", new string[] { ... })>]
type HorseEmoteCommandHandler =  
    class
        inherit AbstractCommandHandler
        interface ICommandHandler
    end
```

The HorseEmoteCommandHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_HorseEmoteCommandHandler__ctor">HorseEmoteCommandHandler</a></td><td>
Initializes a new instance of the HorseEmoteCommandHandler class</td></tr></table>&nbsp;
<a href="#horseemotecommandhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage">DisplayMessage(GameClient, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage_2">DisplayMessage(GamePlayer, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage_1">DisplayMessage(GameClient, String, Object[])</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax">DisplaySyntax(GameClient)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax_1">DisplaySyntax(GameClient, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax_2">DisplaySyntax(GameClient, String, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_IsSpammingCommand">IsSpammingCommand(GamePlayer, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_IsSpammingCommand_1">IsSpammingCommand(GamePlayer, String, Int32)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_HorseEmoteCommandHandler_OnCommand">OnCommand</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_HorseEmoteCommandHandler_SendEmote">SendEmote</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_HorseEmoteCommandHandler_SendEmoteMessage">SendEmoteMessage</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_HorseEmoteCommandHandler_SendEmoteMessages">SendEmoteMessages</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#horseemotecommandhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Commands">DOL.GS.Commands Namespace</a><br />