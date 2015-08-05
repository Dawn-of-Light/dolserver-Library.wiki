# GuildCommandHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.Commands.GuildCommandHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Commands_AbstractCommandHandler">DOL.GS.Commands.AbstractCommandHandler</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Commands.GuildCommandHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Commands">DOL.GS.Commands</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[CmdAttribute("&gc", new string[] { ... }, ePrivLevel.Player, 
	"Guild command (use /gc help for options)", new string[] { ... })]
public class GuildCommandHandler : AbstractCommandHandler, 
	ICommandHandler
```

**VB**<br />
``` VB
<CmdAttribute("&gc", New String() { ... }, ePrivLevel.Player, 
	"Guild command (use /gc help for options)", New String() { ... })>
Public Class GuildCommandHandler
	Inherits AbstractCommandHandler
	Implements ICommandHandler
```

**C++**<br />
``` C++
[CmdAttribute(L"&gc", __gc new array<String^>^ { ... }, 
	ePrivLevel::Player, L"Guild command (use /gc help for options)", 
	__gc new array<String^>^ { ... })]
public ref class GuildCommandHandler : public AbstractCommandHandler, 
	ICommandHandler
```

**F#**<br />
``` F#
[<CmdAttribute("&gc", new string[] { ... }, ePrivLevel.Player, 
	"Guild command (use /gc help for options)", new string[] { ... })>]
type GuildCommandHandler =  
    class
        inherit AbstractCommandHandler
        interface ICommandHandler
    end
```

The GuildCommandHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler__cctor">GuildCommandHandler</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler__ctor">GuildCommandHandler</a></td><td>
Initializes a new instance of the GuildCommandHandler class</td></tr></table>&nbsp;
<a href="#guildcommandhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler_AllianceInvite">AllianceInvite</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler_ConfirmBannerBuy">ConfirmBannerBuy</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler_ConfirmBuffBuy">ConfirmBuffBuy</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler_DisplayEditHelp">DisplayEditHelp</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler_DisplayHelp">DisplayHelp</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage">DisplayMessage(GameClient, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage_2">DisplayMessage(GamePlayer, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage_1">DisplayMessage(GameClient, String, Object[])</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax">DisplaySyntax(GameClient)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax_1">DisplaySyntax(GameClient, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax_2">DisplaySyntax(GameClient, String, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler_EmblemChange">EmblemChange</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler_GCEditCommand">GCEditCommand</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler_IsNearRegistrar">IsNearRegistrar</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_IsSpammingCommand">IsSpammingCommand(GamePlayer, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_IsSpammingCommand_1">IsSpammingCommand(GamePlayer, String, Int32)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler_IsValidGuildName">IsValidGuildName</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler_OnCommand">OnCommand</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_GuildCommandHandler_SendSocialWindowData">SendSocialWindowData</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#guildcommandhandler-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Commands_GuildCommandHandler_AllowedGuildNameChars">AllowedGuildNameChars</a></td><td /></tr></table>&nbsp;
<a href="#guildcommandhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Commands">DOL.GS.Commands Namespace</a><br />