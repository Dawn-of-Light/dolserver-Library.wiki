# InviteToGroupHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.PacketHandler.Client.v168.InviteToGroupHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.PacketHandler.Client.v168.InviteToGroupHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.InviteToGroup, "Handle Invite to Group Request.", 
	eClientStatus.PlayerInGame)]
public class InviteToGroupHandler : IPacketHandler
```

**VB**<br />
``` VB
<PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.InviteToGroup, "Handle Invite to Group Request.", 
	eClientStatus.PlayerInGame)>
Public Class InviteToGroupHandler
	Implements IPacketHandler
```

**C++**<br />
``` C++
[PacketHandlerAttribute(PacketHandlerType::TCP, eClientPackets::InviteToGroup, L"Handle Invite to Group Request.", 
	eClientStatus::PlayerInGame)]
public ref class InviteToGroupHandler : IPacketHandler
```

**F#**<br />
``` F#
[<PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.InviteToGroup, "Handle Invite to Group Request.", 
	eClientStatus.PlayerInGame)>]
type InviteToGroupHandler =  
    class
        interface IPacketHandler
    end
```

The InviteToGroupHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_InviteToGroupHandler__ctor">InviteToGroupHandler</a></td><td>
Initializes a new instance of the InviteToGroupHandler class</td></tr></table>&nbsp;
<a href="#invitetogrouphandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_InviteToGroupHandler_HandlePacket">HandlePacket</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#invitetogrouphandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168 Namespace</a><br />