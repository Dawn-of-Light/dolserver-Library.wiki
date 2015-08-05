# CaptureMission Class
 

\[Missing <summary> documentation for "T:DOL.GS.Quests.CaptureMission"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Quests_AbstractMission">DOL.GS.Quests.AbstractMission</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Quests.CaptureMission<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Quests">DOL.GS.Quests</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class CaptureMission : AbstractMission
```

**VB**<br />
``` VB
Public Class CaptureMission
	Inherits AbstractMission
```

**C++**<br />
``` C++
public ref class CaptureMission : public AbstractMission
```

**F#**<br />
``` F#
type CaptureMission =  
    class
        inherit AbstractMission
    end
```

The CaptureMission type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_CaptureMission__ctor">CaptureMission</a></td><td>
Initializes a new instance of the CaptureMission class</td></tr></table>&nbsp;
<a href="#capturemission-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_CaptureMission_Description">Description</a></td><td> (Overrides <a href="P_DOL_GS_Quests_AbstractMission_Description">AbstractMission.Description</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractMission_MissionType">MissionType</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractMission">AbstractMission</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractMission_Name">Name</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractMission">AbstractMission</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractMission_RewardMoney">RewardMoney</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractMission">AbstractMission</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_CaptureMission_RewardRealmPoints">RewardRealmPoints</a></td><td> (Overrides <a href="P_DOL_GS_Quests_AbstractMission_RewardRealmPoints">AbstractMission.RewardRealmPoints</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Quests_AbstractMission_RewardXP">RewardXP</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractMission">AbstractMission</a>.)</td></tr><tr><td>![Private property](media/privproperty.gif "Private property")</td><td><a href="P_DOL_GS_Quests_AbstractMission_Targets">Targets</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractMission">AbstractMission</a>.)</td></tr></table>&nbsp;
<a href="#capturemission-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_CaptureMission_ExpireMission">ExpireMission</a></td><td> (Overrides <a href="M_DOL_GS_Quests_AbstractMission_ExpireMission">AbstractMission.ExpireMission()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_CaptureMission_FinishMission">FinishMission</a></td><td> (Overrides <a href="M_DOL_GS_Quests_AbstractMission_FinishMission">AbstractMission.FinishMission()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractMission_GetCustomProperty">GetCustomProperty</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractMission">AbstractMission</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_CaptureMission_Notify">Notify</a></td><td> (Overrides <a href="M_DOL_GS_Quests_AbstractMission_Notify">AbstractMission.Notify(DOLEvent, Object, EventArgs)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractMission_RemoveCustomProperty">RemoveCustomProperty</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractMission">AbstractMission</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractMission_SetCustomProperty">SetCustomProperty</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractMission">AbstractMission</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Quests_AbstractMission_UpdateMission">UpdateMission</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractMission">AbstractMission</a>.)</td></tr></table>&nbsp;
<a href="#capturemission-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Quests_AbstractMission_m_customProperties">m_customProperties</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractMission">AbstractMission</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Quests_AbstractMission_m_owner">m_owner</a></td><td> (Inherited from <a href="T_DOL_GS_Quests_AbstractMission">AbstractMission</a>.)</td></tr></table>&nbsp;
<a href="#capturemission-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Quests">DOL.GS.Quests Namespace</a><br />