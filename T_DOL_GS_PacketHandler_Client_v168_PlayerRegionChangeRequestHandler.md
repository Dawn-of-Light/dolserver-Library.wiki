# PlayerRegionChangeRequestHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.PacketHandler.Client.v168.PlayerRegionChangeRequestHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.PacketHandler.Client.v168.PlayerRegionChangeRequestHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.PlayerRegionChangeRequest, 
	"Player Region Change Request handler.", eClientStatus.PlayerInGame)]
public class PlayerRegionChangeRequestHandler : IPacketHandler
```

**VB**<br />
``` VB
<PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.PlayerRegionChangeRequest, 
	"Player Region Change Request handler.", eClientStatus.PlayerInGame)>
Public Class PlayerRegionChangeRequestHandler
	Implements IPacketHandler
```

**C++**<br />
``` C++
[PacketHandlerAttribute(PacketHandlerType::TCP, eClientPackets::PlayerRegionChangeRequest, 
	L"Player Region Change Request handler.", eClientStatus::PlayerInGame)]
public ref class PlayerRegionChangeRequestHandler : IPacketHandler
```

**F#**<br />
``` F#
[<PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.PlayerRegionChangeRequest, 
	"Player Region Change Request handler.", eClientStatus.PlayerInGame)>]
type PlayerRegionChangeRequestHandler =  
    class
        interface IPacketHandler
    end
```

The PlayerRegionChangeRequestHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerRegionChangeRequestHandler__cctor">PlayerRegionChangeRequestHandler</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerRegionChangeRequestHandler__ctor">PlayerRegionChangeRequestHandler</a></td><td>
Initializes a new instance of the PlayerRegionChangeRequestHandler class</td></tr></table>&nbsp;
<a href="#playerregionchangerequesthandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_PlayerRegionChangeRequestHandler_HandlePacket">HandlePacket</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#playerregionchangerequesthandler-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_Client_v168_PlayerRegionChangeRequestHandler_m_customJumpPointHandlers">m_customJumpPointHandlers</a></td><td /></tr></table>&nbsp;
<a href="#playerregionchangerequesthandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168 Namespace</a><br />