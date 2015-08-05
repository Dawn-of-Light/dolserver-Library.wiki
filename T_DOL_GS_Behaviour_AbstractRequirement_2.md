# AbstractRequirement(*TypeN*, *TypeV*) Class
 

\[Missing <summary> documentation for "T:DOL.GS.Behaviour.AbstractRequirement`2"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.Behaviour.AbstractRequirement(TypeN, TypeV)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy" />
**Namespace:**&nbsp;<a href="N_DOL_GS_Behaviour">DOL.GS.Behaviour</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public abstract class AbstractRequirement<TypeN, TypeV> : IBehaviourRequirement

```

**VB**<br />
``` VB
Public MustInherit Class AbstractRequirement(Of TypeN, TypeV)
	Implements IBehaviourRequirement
```

**C++**<br />
``` C++
generic<typename TypeN, typename TypeV>
public ref class AbstractRequirement abstract : IBehaviourRequirement
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type AbstractRequirement<'TypeN, 'TypeV> =  
    class
        interface IBehaviourRequirement
    end
```


#### Type Parameters
&nbsp;<dl><dt>TypeN</dt><dd>\[Missing <typeparam name="TypeN"/> documentation for "T:DOL.GS.Behaviour.AbstractRequirement`2"\]</dd><dt>TypeV</dt><dd>\[Missing <typeparam name="TypeV"/> documentation for "T:DOL.GS.Behaviour.AbstractRequirement`2"\]</dd></dl>&nbsp;
The AbstractRequirement(TypeN, TypeV) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Behaviour_AbstractRequirement_2__cctor">AbstractRequirement(TypeN, TypeV)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_AbstractRequirement_2__ctor">AbstractRequirement(TypeN, TypeV)(GameNPC, eRequirementType, eComparator)</a></td><td>
Initializes a new instance of the AbstractRequirement(TypeN, TypeV) class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_AbstractRequirement_2__ctor_1">AbstractRequirement(TypeN, TypeV)(GameNPC, eRequirementType, Object, Object, eComparator)</a></td><td>
Initializes a new instance of the AbstractRequirement(TypeN, TypeV) class</td></tr></table>&nbsp;
<a href="#abstractrequirement(*typen*,-*typev*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_Comparator">Comparator</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_N">N</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_NPC">NPC</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_RequirementType">RequirementType</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Behaviour_AbstractRequirement_2_V">V</a></td><td /></tr></table>&nbsp;
<a href="#abstractrequirement(*typen*,-*typev*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Behaviour_AbstractRequirement_2_Check">Check</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractRequirement_2_CheckParameter">CheckParameter</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Behaviour_AbstractRequirement_2_compare">compare(Int32, Int32, eComparator)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Behaviour_AbstractRequirement_2_compare_1">compare(Int64, Int64, eComparator)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Behaviour_AbstractRequirement_2_GetDefaultValue">GetDefaultValue</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#abstractrequirement(*typen*,-*typev*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Behaviour">DOL.GS.Behaviour Namespace</a><br />

## Inheritance HierarchySystem.Object<br />&nbsp;&nbsp;DOL.GS.Behaviour.AbstractRequirement(TypeN, TypeV)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_ClassRequirement">DOL.GS.Behaviour.Requirements.ClassRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_DistanceRequirement">DOL.GS.Behaviour.Requirements.DistanceRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_EncumbranceMaxRequirement">DOL.GS.Behaviour.Requirements.EncumbranceMaxRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_EncumbranceRequirement">DOL.GS.Behaviour.Requirements.EncumbranceRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_EnduranceRequirement">DOL.GS.Behaviour.Requirements.EnduranceRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_EquippedItemRequirement">DOL.GS.Behaviour.Requirements.EquippedItemRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_GenderRequirement">DOL.GS.Behaviour.Requirements.GenderRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_GoldRequirement">DOL.GS.Behaviour.Requirements.GoldRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_GroupLevelRequirement">DOL.GS.Behaviour.Requirements.GroupLevelRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_GroupNumberRequirement">DOL.GS.Behaviour.Requirements.GroupNumberRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_GuildRequirement">DOL.GS.Behaviour.Requirements.GuildRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_HealthMaxRequirement">DOL.GS.Behaviour.Requirements.HealthMaxRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_HealthRequirement">DOL.GS.Behaviour.Requirements.HealthRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_InventoryItemRequirement">DOL.GS.Behaviour.Requirements.InventoryItemRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_LevelRequirement">DOL.GS.Behaviour.Requirements.LevelRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_ManaMaxRequirement">DOL.GS.Behaviour.Requirements.ManaMaxRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_ManaRequirement">DOL.GS.Behaviour.Requirements.ManaRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_RaceRequirement">DOL.GS.Behaviour.Requirements.RaceRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_RandomChanceRequirement">DOL.GS.Behaviour.Requirements.RandomChanceRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_RealmLevelRequirement">DOL.GS.Behaviour.Requirements.RealmLevelRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_RealmPointsRequirement">DOL.GS.Behaviour.Requirements.RealmPointsRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_RealmRequirement">DOL.GS.Behaviour.Requirements.RealmRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Behaviour_Requirements_RegionRequirement">DOL.GS.Behaviour.Requirements.RegionRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Requirements_QuestCompletedRequirement">DOL.GS.Quests.Requirements.QuestCompletedRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Requirements_QuestGivableRequirement">DOL.GS.Quests.Requirements.QuestGivableRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Requirements_QuestPendingRequirement">DOL.GS.Quests.Requirements.QuestPendingRequirement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Quests_Requirements_QuestStepRequirement">DOL.GS.Quests.Requirements.QuestStepRequirement</a><br />