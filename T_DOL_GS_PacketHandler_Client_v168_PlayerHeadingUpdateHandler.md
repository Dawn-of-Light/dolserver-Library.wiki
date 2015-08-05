# PlayerHeadingUpdateHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.PacketHandler.Client.v168.PlayerHeadingUpdateHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.PacketHandler.Client.v168.PlayerHeadingUpdateHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.PlayerHeadingUpdate, "Handles Player Heading Update (Short State)", 
	eClientStatus.PlayerInGame)]
public class PlayerHeadingUpdateHandler : IPacketHandler
```

**VB**<br />
``` VB
<PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.PlayerHeadingUpdate, "Handles Player Heading Update (Short State)", 
	eClientStatus.PlayerInGame)>
Public Class PlayerHeadingUpdateHandler
	Implements IPacketHandler
```

**C++**<br />
``` C++
[PacketHandlerAttribute(PacketHandlerType::TCP, eClientPackets::PlayerHeadingUpdate, 
	L"Handles Player Heading Update (Short State)", eClientStatus::PlayerInGame)]
public ref class PlayerHeadingUpdateHandler : IPacketHandler
```

**F#**<br />
``` F#
[<PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.PlayerHeadingUpdate, 
	"Handles Player Heading Update (Short State)", eClientStatus.PlayerInGame)>]
type PlayerHeadingUpdateHandler =  
    class
        interface IPacketHandler
    end
```

The PlayerHeadingUpdateHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerHeadingUpdateHandler__cctor">PlayerHeadingUpdateHandler</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerHeadingUpdateHandler__ctor">PlayerHeadingUpdateHandler</a></td><td>
Initializes a new instance of the PlayerHeadingUpdateHandler class</td></tr></table>&nbsp;
<a href="#playerheadingupdatehandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerHeadingUpdateHandler_HandlePacket">HandlePacket</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#playerheadingupdatehandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168 Namespace</a><br />