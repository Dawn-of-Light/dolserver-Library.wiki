# GameLivingInventory Class
 

\[Missing <summary> documentation for "T:DOL.GS.GameLivingInventory"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.GameLivingInventory<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_GameNPCInventory">DOL.GS.GameNPCInventory</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_GameNpcInventoryTemplate">DOL.GS.GameNpcInventoryTemplate</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_GamePlayerInventory">DOL.GS.GamePlayerInventory</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_Server_TestInventory">DOL.Server.TestInventory</a><br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public abstract class GameLivingInventory : IGameInventory
```

**VB**<br />
``` VB
Public MustInherit Class GameLivingInventory
	Implements IGameInventory
```

**C++**<br />
``` C++
public ref class GameLivingInventory abstract : IGameInventory
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type GameLivingInventory =  
    class
        interface IGameInventory
    end
```

The GameLivingInventory type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_GameLivingInventory__cctor">GameLivingInventory</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_GameLivingInventory__ctor">GameLivingInventory</a></td><td>
Initializes a new instance of the GameLivingInventory class</td></tr></table>&nbsp;
<a href="#gamelivinginventory-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameLivingInventory_AllItems">AllItems</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameLivingInventory_EquippedItems">EquippedItems</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameLivingInventory_InventoryWeight">InventoryWeight</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameLivingInventory_VisibleItems">VisibleItems</a></td><td /></tr></table>&nbsp;
<a href="#gamelivinginventory-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_AddCountToStack">AddCountToStack</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_AddItem">AddItem</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_AddTemplate">AddTemplate</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_AddTradeItem">AddTradeItem</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_BeginChanges">BeginChanges</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_ClearInventory">ClearInventory</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_GameLivingInventory_CombineItems">CombineItems</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_CommitChanges">CommitChanges</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_CountItemTemplate">CountItemTemplate</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_CountSlots">CountSlots</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_GameLivingInventory_ExchangeItems">ExchangeItems</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_FindFirstEmptySlot">FindFirstEmptySlot</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_FindFirstFullSlot">FindFirstFullSlot</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_FindLastEmptySlot">FindLastEmptySlot</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_FindLastFullSlot">FindLastFullSlot</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_GameLivingInventory_FindSlot">FindSlot</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_GetFirstItemByID">GetFirstItemByID</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_GetFirstItemByName">GetFirstItemByName</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_GetFirstItemByObjectType">GetFirstItemByObjectType</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_GetItem">GetItem</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_GetItemRange">GetItemRange</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_GameLivingInventory_GetValidInventorySlot">GetValidInventorySlot</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_IsSlotsFree">IsSlotsFree</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_LoadFromDatabase">LoadFromDatabase</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_MoveItem">MoveItem</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_RemoveCountFromStack">RemoveCountFromStack</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_RemoveItem">RemoveItem</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_RemoveTemplate">RemoveTemplate</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_RemoveTradeItem">RemoveTradeItem</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLivingInventory_SaveIntoDatabase">SaveIntoDatabase</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_GameLivingInventory_StackItems">StackItems</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_GameLivingInventory_UpdateChangedSlots">UpdateChangedSlots</a></td><td /></tr></table>&nbsp;
<a href="#gamelivinginventory-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameLivingInventory_EQUIP_SLOTS">EQUIP_SLOTS</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_GameLivingInventory_m_changedSlots">m_changedSlots</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_GameLivingInventory_m_changesCounter">m_changesCounter</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_GameLivingInventory_m_items">m_items</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameLivingInventory_VISIBLE_SLOTS">VISIBLE_SLOTS</a></td><td /></tr></table>&nbsp;
<a href="#gamelivinginventory-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />