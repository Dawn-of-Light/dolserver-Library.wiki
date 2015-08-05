# EmblemDialogReponseHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.PacketHandler.Client.v168.EmblemDialogReponseHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.PacketHandler.Client.v168.EmblemDialogReponseHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.EmblemDialogResponse, 
	"Handles when a player chooses a guild emblem", eClientStatus.PlayerInGame)]
public class EmblemDialogReponseHandler : IPacketHandler
```

**VB**<br />
``` VB
<PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.EmblemDialogResponse, 
	"Handles when a player chooses a guild emblem", eClientStatus.PlayerInGame)>
Public Class EmblemDialogReponseHandler
	Implements IPacketHandler
```

**C++**<br />
``` C++
[PacketHandlerAttribute(PacketHandlerType::TCP, eClientPackets::EmblemDialogResponse, 
	L"Handles when a player chooses a guild emblem", eClientStatus::PlayerInGame)]
public ref class EmblemDialogReponseHandler : IPacketHandler
```

**F#**<br />
``` F#
[<PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.EmblemDialogResponse, 
	"Handles when a player chooses a guild emblem", eClientStatus.PlayerInGame)>]
type EmblemDialogReponseHandler =  
    class
        interface IPacketHandler
    end
```

The EmblemDialogReponseHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_EmblemDialogReponseHandler__ctor">EmblemDialogReponseHandler</a></td><td>
Initializes a new instance of the EmblemDialogReponseHandler class</td></tr></table>&nbsp;
<a href="#emblemdialogreponsehandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_EmblemDialogReponseHandler_HandlePacket">HandlePacket</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#emblemdialogreponsehandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168 Namespace</a><br />