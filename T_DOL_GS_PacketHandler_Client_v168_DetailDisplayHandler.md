# DetailDisplayHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.PacketHandler.Client.v168.DetailDisplayHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.PacketHandler.Client.v168.DetailDisplayHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.DetailRequest, "Handles detail display", 
	eClientStatus.PlayerInGame)]
public class DetailDisplayHandler : IPacketHandler
```

**VB**<br />
``` VB
<PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.DetailRequest, "Handles detail display", 
	eClientStatus.PlayerInGame)>
Public Class DetailDisplayHandler
	Implements IPacketHandler
```

**C++**<br />
``` C++
[PacketHandlerAttribute(PacketHandlerType::TCP, eClientPackets::DetailRequest, L"Handles detail display", 
	eClientStatus::PlayerInGame)]
public ref class DetailDisplayHandler : IPacketHandler
```

**F#**<br />
``` F#
[<PacketHandlerAttribute(PacketHandlerType.TCP, eClientPackets.DetailRequest, "Handles detail display", 
	eClientStatus.PlayerInGame)>]
type DetailDisplayHandler =  
    class
        interface IPacketHandler
    end
```

The DetailDisplayHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler__cctor">DetailDisplayHandler</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler__ctor">DetailDisplayHandler</a></td><td>
Initializes a new instance of the DetailDisplayHandler class</td></tr></table>&nbsp;
<a href="#detaildisplayhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_DelveAbility">DelveAbility</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_DelveRealmAbility">DelveRealmAbility</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_DelveSong">DelveSong</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_DelveSpell">DelveSpell</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_DelveStyle">DelveStyle</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_GetShortItemInfo">GetShortItemInfo</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_HandlePacket">HandlePacket</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_IsPvEBonus">IsPvEBonus</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteBonusLine">WriteBonusLine</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteClassicArmorInfos">WriteClassicArmorInfos</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteClassicShieldInfos">WriteClassicShieldInfos(IList(String), InventoryItem, GameClient)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteClassicShieldInfos_1">WriteClassicShieldInfos(IList(String), ItemTemplate, GameClient)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteClassicWeaponInfos">WriteClassicWeaponInfos</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteFocusLine">WriteFocusLine</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteHorseInfo">WriteHorseInfo(IList(String), InventoryItem, GameClient, String)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteHorseInfo_1">WriteHorseInfo(IList(String), ItemTemplate, GameClient, String)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteMagicalBonuses">WriteMagicalBonuses(IList(String), InventoryItem, GameClient, Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteMagicalBonuses_1">WriteMagicalBonuses(IList(String), ItemTemplate, GameClient, Boolean)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WritePoisonInfo">WritePoisonInfo(IList(String), InventoryItem, GameClient)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WritePoisonInfo_1">WritePoisonInfo(IList(String), ItemTemplate, GameClient)</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WritePotionInfo">WritePotionInfo(IList(String), InventoryItem, GameClient)</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WritePotionInfo_1">WritePotionInfo(IList(String), ItemTemplate, GameClient)</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WritePotionSpellsInfos">WritePotionSpellsInfos</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteSpellInfo">WriteSpellInfo</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteStyleInfo">WriteStyleInfo</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteTechnicalInfo">WriteTechnicalInfo(IList(String), GameClient, InventoryItem)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteTechnicalInfo_1">WriteTechnicalInfo(IList(String), GameClient, InventoryItem, Int32, Int32)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteUsableClasses">WriteUsableClasses(IList(String), InventoryItem, GameClient)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_WriteUsableClasses_1">WriteUsableClasses(IList(String), ItemTemplate, GameClient)</a></td><td /></tr></table>&nbsp;
<a href="#detaildisplayhandler-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_PacketHandler_Client_v168_DetailDisplayHandler_log">log</a></td><td /></tr></table>&nbsp;
<a href="#detaildisplayhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168 Namespace</a><br />