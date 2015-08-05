# PacketProcessor Class
 

\[Missing <summary> documentation for "T:DOL.GS.PacketHandler.PacketProcessor"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.PacketHandler.PacketProcessor<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class PacketProcessor
```

**VB**<br />
``` VB
Public Class PacketProcessor
```

**C++**<br />
``` C++
public ref class PacketProcessor
```

**F#**<br />
``` F#
type PacketProcessor =  class end
```

The PacketProcessor type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor__cctor">PacketProcessor</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor__ctor">PacketProcessor</a></td><td>
Initializes a new instance of the PacketProcessor class</td></tr></table>&nbsp;
<a href="#packetprocessor-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_PacketHandler_PacketProcessor_Encoding">Encoding</a></td><td /></tr></table>&nbsp;
<a href="#packetprocessor-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_AsyncTcpSendCallback">AsyncTcpSendCallback</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_AsyncUdpSendCallback">AsyncUdpSendCallback</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_CalculateChecksum">CalculateChecksum</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_CombinePackets">CombinePackets</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_GetConnectionThreadpoolStacks">GetConnectionThreadpoolStacks</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_GetLastPackets">GetLastPackets</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_HandlePacket">HandlePacket</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_HandlePacketTimeout">HandlePacketTimeout</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_OnDisconnect">OnDisconnect</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_OnScriptCompiled">OnScriptCompiled</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_ReceiveBytes">ReceiveBytes</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_RegisterPacketHandler">RegisterPacketHandler</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_SavePacket">SavePacket</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_SearchPacketHandlers">SearchPacketHandlers</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_SendTCP_1">SendTCP(Byte[])</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_SendTCP">SendTCP(GSTCPPacketOut)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_SendTCPRaw">SendTCPRaw</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_SendUDP_1">SendUDP(Byte[], Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_SendUDP">SendUDP(GSUDPPacketOut, Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_PacketProcessor_SendUDPRaw">SendUDPRaw</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#packetprocessor-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_activePacketHandler">m_activePacketHandler</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_activePacketThreads">m_activePacketThreads</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_asyncTcpCallback">m_asyncTcpCallback</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_client">m_client</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_encoding">m_encoding</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_handlerThreadID">m_handlerThreadID</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_lastPackets">m_lastPackets</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_packetHandlers">m_packetHandlers</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_sendingTcp">m_sendingTcp</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_tcpQueue">m_tcpQueue</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_tcpSendBuffer">m_tcpSendBuffer</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_udpCounter">m_udpCounter</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_udpQueue">m_udpQueue</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_m_udpSendBuffer">m_udpSendBuffer</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_PacketHandler_PacketProcessor_MAX_LAST_PACKETS">MAX_LAST_PACKETS</a></td><td /></tr></table>&nbsp;
<a href="#packetprocessor-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />