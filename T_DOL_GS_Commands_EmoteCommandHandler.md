# EmoteCommandHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.Commands.EmoteCommandHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Commands_AbstractCommandHandler">DOL.GS.Commands.AbstractCommandHandler</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Commands.EmoteCommandHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Commands">DOL.GS.Commands</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[CmdAttribute("&salute", ePrivLevel.Player, "Makes a stiff salute", 
	new string[] { ... })]
[CmdAttribute("&cheer", ePrivLevel.Player, "Cheer with both hands in the air", 
	new string[] { ... })]
[CmdAttribute("&curtsey", ePrivLevel.Player, "Give a low curtsey", 
	new string[] { ... })]
[CmdAttribute("&dance", ePrivLevel.Player, "Dance a little jig", 
	new string[] { ... })]
[CmdAttribute("&dismiss", ePrivLevel.Player, "Make a dismissing gesture", 
	new string[] { ... })]
[CmdAttribute("&flex", ePrivLevel.Player, "Makes a flexing gesture", 
	new string[] { ... })]
[CmdAttribute("&hug", ePrivLevel.Player, "Makes a hugging gesture", 
	new string[] { ... })]
[CmdAttribute("&induct", ePrivLevel.Player, "Make a ceremonial induction gesture", 
	new string[] { ... })]
[CmdAttribute("&kiss", ePrivLevel.Player, "Blow a kiss", new string[] { ... })]
[CmdAttribute("&laugh", ePrivLevel.Player, "Makes a laughing gesture", 
	new string[] { ... })]
[CmdAttribute("&military", ePrivLevel.Player, "A military salute", 
	new string[] { ... })]
[CmdAttribute("&no", ePrivLevel.Player, "Shake your head", new string[] { ... })]
[CmdAttribute("&point", ePrivLevel.Player, "Points to something in front of you", 
	new string[] { ... })]
[CmdAttribute("&ponder", ePrivLevel.Player, "For when you just want to go "hmmmmmmm"", 
	new string[] { ... })]
[CmdAttribute("&present", ePrivLevel.Player, "To present someone with something", 
	new string[] { ... })]
[CmdAttribute("&raise", ePrivLevel.Player, "Raise your hand, as in volunteering or getting attention", 
	new string[] { ... })]
[CmdAttribute("&rude", ePrivLevel.Player, "A rude gesture", new string[] { ... })]
[CmdAttribute("&shrug", ePrivLevel.Player, "Shrug your shoulders", 
	new string[] { ... })]
[CmdAttribute("&slap", ePrivLevel.Player, "Slap someone", new string[] { ... })]
[CmdAttribute("&slit", ePrivLevel.Player, "Let your enemy know what you want to do to him", 
	new string[] { ... })]
[CmdAttribute("&surrender", ePrivLevel.Player, "I give up!", new string[] { ... })]
[CmdAttribute("&taunt", ePrivLevel.Player, "A very mean gesture when you really want to insult someone", 
	new string[] { ... })]
[CmdAttribute("&victory", ePrivLevel.Player, "Make a victory cheer", 
	new string[] { ... })]
[CmdAttribute("&wave", ePrivLevel.Player, "Makes a waving gesture", 
	new string[] { ... })]
[CmdAttribute("&yes", ePrivLevel.Player, "Nod your head", new string[] { ... })]
[CmdAttribute("&sweat", ePrivLevel.Player, "sweat", new string[] { ... })]
[CmdAttribute("&stagger", ePrivLevel.Player, "stagger", new string[] { ... })]
[CmdAttribute("&yawn", ePrivLevel.Player, "yawn", new string[] { ... })]
[CmdAttribute("&doh", ePrivLevel.Player, "doh", new string[] { ... })]
[CmdAttribute("&charge", ePrivLevel.Player, "Onward!", new string[] { ... })]
[CmdAttribute("&shiver", ePrivLevel.Player, "shiver", new string[] { ... })]
[CmdAttribute("&rofl", ePrivLevel.Player, "rofl", new string[] { ... })]
[CmdAttribute("&mememe", ePrivLevel.Player, "mememe", new string[] { ... })]
[CmdAttribute("&worship", ePrivLevel.Player, "worship", new string[] { ... })]
[CmdAttribute("&drink", ePrivLevel.Player, "drink", new string[] { ... })]
[CmdAttribute("&angry", ePrivLevel.Player, "Look angrily around", 
	new string[] { ... })]
[CmdAttribute("&lookfar", ePrivLevel.Player, "Lets you look into the distance", 
	new string[] { ... })]
[CmdAttribute("&smile", ePrivLevel.Player, "Make a big smile", 
	new string[] { ... })]
[CmdAttribute("&stench", ePrivLevel.Player, "Wave away the local stench", 
	new string[] { ... })]
[CmdAttribute("&confuse", ePrivLevel.Player, "Confused", new string[] { ... })]
[CmdAttribute("&clap", ePrivLevel.Player, "Make a clapping gesture", 
	new string[] { ... })]
[CmdAttribute("&cry", ePrivLevel.Player, "Sob pathetically", new string[] { ... })]
[CmdAttribute("&bang", ePrivLevel.Player, "Bang on your shield", 
	new string[] { ... })]
[CmdAttribute("&beckon", ePrivLevel.Player, "Makes a beckoning gesture with character's hand", 
	new string[] { ... })]
[CmdAttribute("&beg", ePrivLevel.Player, "Plea for items or money", 
	new string[] { ... })]
[CmdAttribute("&blush", ePrivLevel.Player, "Act in a shy manner", 
	new string[] { ... })]
[CmdAttribute("&bow", ePrivLevel.Player, "Give an honorable bow", 
	new string[] { ... })]
public class EmoteCommandHandler : AbstractCommandHandler, 
	ICommandHandler
```

**VB**<br />
``` VB
<CmdAttribute("&salute", ePrivLevel.Player, "Makes a stiff salute", 
	New String() { ... })>
<CmdAttribute("&cheer", ePrivLevel.Player, "Cheer with both hands in the air", 
	New String() { ... })>
<CmdAttribute("&curtsey", ePrivLevel.Player, "Give a low curtsey", 
	New String() { ... })>
<CmdAttribute("&dance", ePrivLevel.Player, "Dance a little jig", 
	New String() { ... })>
<CmdAttribute("&dismiss", ePrivLevel.Player, "Make a dismissing gesture", 
	New String() { ... })>
<CmdAttribute("&flex", ePrivLevel.Player, "Makes a flexing gesture", 
	New String() { ... })>
<CmdAttribute("&hug", ePrivLevel.Player, "Makes a hugging gesture", 
	New String() { ... })>
<CmdAttribute("&induct", ePrivLevel.Player, "Make a ceremonial induction gesture", 
	New String() { ... })>
<CmdAttribute("&kiss", ePrivLevel.Player, "Blow a kiss", New String() { ... })>
<CmdAttribute("&laugh", ePrivLevel.Player, "Makes a laughing gesture", 
	New String() { ... })>
<CmdAttribute("&military", ePrivLevel.Player, "A military salute", 
	New String() { ... })>
<CmdAttribute("&no", ePrivLevel.Player, "Shake your head", New String() { ... })>
<CmdAttribute("&point", ePrivLevel.Player, "Points to something in front of you", 
	New String() { ... })>
<CmdAttribute("&ponder", ePrivLevel.Player, "For when you just want to go "hmmmmmmm"", 
	New String() { ... })>
<CmdAttribute("&present", ePrivLevel.Player, "To present someone with something", 
	New String() { ... })>
<CmdAttribute("&raise", ePrivLevel.Player, "Raise your hand, as in volunteering or getting attention", 
	New String() { ... })>
<CmdAttribute("&rude", ePrivLevel.Player, "A rude gesture", New String() { ... })>
<CmdAttribute("&shrug", ePrivLevel.Player, "Shrug your shoulders", 
	New String() { ... })>
<CmdAttribute("&slap", ePrivLevel.Player, "Slap someone", New String() { ... })>
<CmdAttribute("&slit", ePrivLevel.Player, "Let your enemy know what you want to do to him", 
	New String() { ... })>
<CmdAttribute("&surrender", ePrivLevel.Player, "I give up!", New String() { ... })>
<CmdAttribute("&taunt", ePrivLevel.Player, "A very mean gesture when you really want to insult someone", 
	New String() { ... })>
<CmdAttribute("&victory", ePrivLevel.Player, "Make a victory cheer", 
	New String() { ... })>
<CmdAttribute("&wave", ePrivLevel.Player, "Makes a waving gesture", 
	New String() { ... })>
<CmdAttribute("&yes", ePrivLevel.Player, "Nod your head", New String() { ... })>
<CmdAttribute("&sweat", ePrivLevel.Player, "sweat", New String() { ... })>
<CmdAttribute("&stagger", ePrivLevel.Player, "stagger", New String() { ... })>
<CmdAttribute("&yawn", ePrivLevel.Player, "yawn", New String() { ... })>
<CmdAttribute("&doh", ePrivLevel.Player, "doh", New String() { ... })>
<CmdAttribute("&charge", ePrivLevel.Player, "Onward!", New String() { ... })>
<CmdAttribute("&shiver", ePrivLevel.Player, "shiver", New String() { ... })>
<CmdAttribute("&rofl", ePrivLevel.Player, "rofl", New String() { ... })>
<CmdAttribute("&mememe", ePrivLevel.Player, "mememe", New String() { ... })>
<CmdAttribute("&worship", ePrivLevel.Player, "worship", New String() { ... })>
<CmdAttribute("&drink", ePrivLevel.Player, "drink", New String() { ... })>
<CmdAttribute("&angry", ePrivLevel.Player, "Look angrily around", 
	New String() { ... })>
<CmdAttribute("&lookfar", ePrivLevel.Player, "Lets you look into the distance", 
	New String() { ... })>
<CmdAttribute("&smile", ePrivLevel.Player, "Make a big smile", 
	New String() { ... })>
<CmdAttribute("&stench", ePrivLevel.Player, "Wave away the local stench", 
	New String() { ... })>
<CmdAttribute("&confuse", ePrivLevel.Player, "Confused", New String() { ... })>
<CmdAttribute("&clap", ePrivLevel.Player, "Make a clapping gesture", 
	New String() { ... })>
<CmdAttribute("&cry", ePrivLevel.Player, "Sob pathetically", New String() { ... })>
<CmdAttribute("&bang", ePrivLevel.Player, "Bang on your shield", 
	New String() { ... })>
<CmdAttribute("&beckon", ePrivLevel.Player, "Makes a beckoning gesture with character's hand", 
	New String() { ... })>
<CmdAttribute("&beg", ePrivLevel.Player, "Plea for items or money", 
	New String() { ... })>
<CmdAttribute("&blush", ePrivLevel.Player, "Act in a shy manner", 
	New String() { ... })>
<CmdAttribute("&bow", ePrivLevel.Player, "Give an honorable bow", 
	New String() { ... })>
Public Class EmoteCommandHandler
	Inherits AbstractCommandHandler
	Implements ICommandHandler
```

**C++**<br />
``` C++
[CmdAttribute(L"&salute", ePrivLevel::Player, L"Makes a stiff salute", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&cheer", ePrivLevel::Player, L"Cheer with both hands in the air", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&curtsey", ePrivLevel::Player, L"Give a low curtsey", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&dance", ePrivLevel::Player, L"Dance a little jig", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&dismiss", ePrivLevel::Player, L"Make a dismissing gesture", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&flex", ePrivLevel::Player, L"Makes a flexing gesture", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&hug", ePrivLevel::Player, L"Makes a hugging gesture", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&induct", ePrivLevel::Player, L"Make a ceremonial induction gesture", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&kiss", ePrivLevel::Player, L"Blow a kiss", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&laugh", ePrivLevel::Player, L"Makes a laughing gesture", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&military", ePrivLevel::Player, L"A military salute", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&no", ePrivLevel::Player, L"Shake your head", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&point", ePrivLevel::Player, L"Points to something in front of you", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&ponder", ePrivLevel::Player, L"For when you just want to go "hmmmmmmm"", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&present", ePrivLevel::Player, L"To present someone with something", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&raise", ePrivLevel::Player, L"Raise your hand, as in volunteering or getting attention", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&rude", ePrivLevel::Player, L"A rude gesture", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&shrug", ePrivLevel::Player, L"Shrug your shoulders", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&slap", ePrivLevel::Player, L"Slap someone", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&slit", ePrivLevel::Player, L"Let your enemy know what you want to do to him", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&surrender", ePrivLevel::Player, L"I give up!", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&taunt", ePrivLevel::Player, L"A very mean gesture when you really want to insult someone", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&victory", ePrivLevel::Player, L"Make a victory cheer", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&wave", ePrivLevel::Player, L"Makes a waving gesture", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&yes", ePrivLevel::Player, L"Nod your head", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&sweat", ePrivLevel::Player, L"sweat", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&stagger", ePrivLevel::Player, L"stagger", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&yawn", ePrivLevel::Player, L"yawn", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&doh", ePrivLevel::Player, L"doh", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&charge", ePrivLevel::Player, L"Onward!", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&shiver", ePrivLevel::Player, L"shiver", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&rofl", ePrivLevel::Player, L"rofl", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&mememe", ePrivLevel::Player, L"mememe", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&worship", ePrivLevel::Player, L"worship", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&drink", ePrivLevel::Player, L"drink", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&angry", ePrivLevel::Player, L"Look angrily around", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&lookfar", ePrivLevel::Player, L"Lets you look into the distance", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&smile", ePrivLevel::Player, L"Make a big smile", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&stench", ePrivLevel::Player, L"Wave away the local stench", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&confuse", ePrivLevel::Player, L"Confused", __gc new array<String^>^ { ... })]
[CmdAttribute(L"&clap", ePrivLevel::Player, L"Make a clapping gesture", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&cry", ePrivLevel::Player, L"Sob pathetically", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&bang", ePrivLevel::Player, L"Bang on your shield", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&beckon", ePrivLevel::Player, L"Makes a beckoning gesture with character's hand", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&beg", ePrivLevel::Player, L"Plea for items or money", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&blush", ePrivLevel::Player, L"Act in a shy manner", 
	__gc new array<String^>^ { ... })]
[CmdAttribute(L"&bow", ePrivLevel::Player, L"Give an honorable bow", 
	__gc new array<String^>^ { ... })]
public ref class EmoteCommandHandler : public AbstractCommandHandler, 
	ICommandHandler
```

**F#**<br />
``` F#
[<CmdAttribute("&salute", ePrivLevel.Player, "Makes a stiff salute", 
	new string[] { ... })>]
[<CmdAttribute("&cheer", ePrivLevel.Player, "Cheer with both hands in the air", 
	new string[] { ... })>]
[<CmdAttribute("&curtsey", ePrivLevel.Player, "Give a low curtsey", 
	new string[] { ... })>]
[<CmdAttribute("&dance", ePrivLevel.Player, "Dance a little jig", 
	new string[] { ... })>]
[<CmdAttribute("&dismiss", ePrivLevel.Player, "Make a dismissing gesture", 
	new string[] { ... })>]
[<CmdAttribute("&flex", ePrivLevel.Player, "Makes a flexing gesture", 
	new string[] { ... })>]
[<CmdAttribute("&hug", ePrivLevel.Player, "Makes a hugging gesture", 
	new string[] { ... })>]
[<CmdAttribute("&induct", ePrivLevel.Player, "Make a ceremonial induction gesture", 
	new string[] { ... })>]
[<CmdAttribute("&kiss", ePrivLevel.Player, "Blow a kiss", new string[] { ... })>]
[<CmdAttribute("&laugh", ePrivLevel.Player, "Makes a laughing gesture", 
	new string[] { ... })>]
[<CmdAttribute("&military", ePrivLevel.Player, "A military salute", 
	new string[] { ... })>]
[<CmdAttribute("&no", ePrivLevel.Player, "Shake your head", new string[] { ... })>]
[<CmdAttribute("&point", ePrivLevel.Player, "Points to something in front of you", 
	new string[] { ... })>]
[<CmdAttribute("&ponder", ePrivLevel.Player, "For when you just want to go "hmmmmmmm"", 
	new string[] { ... })>]
[<CmdAttribute("&present", ePrivLevel.Player, "To present someone with something", 
	new string[] { ... })>]
[<CmdAttribute("&raise", ePrivLevel.Player, "Raise your hand, as in volunteering or getting attention", 
	new string[] { ... })>]
[<CmdAttribute("&rude", ePrivLevel.Player, "A rude gesture", new string[] { ... })>]
[<CmdAttribute("&shrug", ePrivLevel.Player, "Shrug your shoulders", 
	new string[] { ... })>]
[<CmdAttribute("&slap", ePrivLevel.Player, "Slap someone", new string[] { ... })>]
[<CmdAttribute("&slit", ePrivLevel.Player, "Let your enemy know what you want to do to him", 
	new string[] { ... })>]
[<CmdAttribute("&surrender", ePrivLevel.Player, "I give up!", new string[] { ... })>]
[<CmdAttribute("&taunt", ePrivLevel.Player, "A very mean gesture when you really want to insult someone", 
	new string[] { ... })>]
[<CmdAttribute("&victory", ePrivLevel.Player, "Make a victory cheer", 
	new string[] { ... })>]
[<CmdAttribute("&wave", ePrivLevel.Player, "Makes a waving gesture", 
	new string[] { ... })>]
[<CmdAttribute("&yes", ePrivLevel.Player, "Nod your head", new string[] { ... })>]
[<CmdAttribute("&sweat", ePrivLevel.Player, "sweat", new string[] { ... })>]
[<CmdAttribute("&stagger", ePrivLevel.Player, "stagger", new string[] { ... })>]
[<CmdAttribute("&yawn", ePrivLevel.Player, "yawn", new string[] { ... })>]
[<CmdAttribute("&doh", ePrivLevel.Player, "doh", new string[] { ... })>]
[<CmdAttribute("&charge", ePrivLevel.Player, "Onward!", new string[] { ... })>]
[<CmdAttribute("&shiver", ePrivLevel.Player, "shiver", new string[] { ... })>]
[<CmdAttribute("&rofl", ePrivLevel.Player, "rofl", new string[] { ... })>]
[<CmdAttribute("&mememe", ePrivLevel.Player, "mememe", new string[] { ... })>]
[<CmdAttribute("&worship", ePrivLevel.Player, "worship", new string[] { ... })>]
[<CmdAttribute("&drink", ePrivLevel.Player, "drink", new string[] { ... })>]
[<CmdAttribute("&angry", ePrivLevel.Player, "Look angrily around", 
	new string[] { ... })>]
[<CmdAttribute("&lookfar", ePrivLevel.Player, "Lets you look into the distance", 
	new string[] { ... })>]
[<CmdAttribute("&smile", ePrivLevel.Player, "Make a big smile", 
	new string[] { ... })>]
[<CmdAttribute("&stench", ePrivLevel.Player, "Wave away the local stench", 
	new string[] { ... })>]
[<CmdAttribute("&confuse", ePrivLevel.Player, "Confused", new string[] { ... })>]
[<CmdAttribute("&clap", ePrivLevel.Player, "Make a clapping gesture", 
	new string[] { ... })>]
[<CmdAttribute("&cry", ePrivLevel.Player, "Sob pathetically", new string[] { ... })>]
[<CmdAttribute("&bang", ePrivLevel.Player, "Bang on your shield", 
	new string[] { ... })>]
[<CmdAttribute("&beckon", ePrivLevel.Player, "Makes a beckoning gesture with character's hand", 
	new string[] { ... })>]
[<CmdAttribute("&beg", ePrivLevel.Player, "Plea for items or money", 
	new string[] { ... })>]
[<CmdAttribute("&blush", ePrivLevel.Player, "Act in a shy manner", 
	new string[] { ... })>]
[<CmdAttribute("&bow", ePrivLevel.Player, "Give an honorable bow", 
	new string[] { ... })>]
type EmoteCommandHandler =  
    class
        inherit AbstractCommandHandler
        interface ICommandHandler
    end
```

The EmoteCommandHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_EmoteCommandHandler__ctor">EmoteCommandHandler</a></td><td>
Initializes a new instance of the EmoteCommandHandler class</td></tr></table>&nbsp;
<a href="#emotecommandhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage">DisplayMessage(GameClient, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage_2">DisplayMessage(GamePlayer, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplayMessage_1">DisplayMessage(GameClient, String, Object[])</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax">DisplaySyntax(GameClient)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax_1">DisplaySyntax(GameClient, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_DisplaySyntax_2">DisplaySyntax(GameClient, String, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_IsSpammingCommand">IsSpammingCommand(GamePlayer, String)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_AbstractCommandHandler_IsSpammingCommand_1">IsSpammingCommand(GamePlayer, String, Int32)</a></td><td> (Inherited from <a href="T_DOL_GS_Commands_AbstractCommandHandler">AbstractCommandHandler</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Commands_EmoteCommandHandler_OnCommand">OnCommand</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_EmoteCommandHandler_SendEmote">SendEmote</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_EmoteCommandHandler_SendEmoteMessage">SendEmoteMessage</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Commands_EmoteCommandHandler_SendEmoteMessages">SendEmoteMessages</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#emotecommandhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Commands">DOL.GS.Commands Namespace</a><br />