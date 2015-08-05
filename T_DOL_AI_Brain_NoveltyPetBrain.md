# NoveltyPetBrain Class
 

\[Missing <summary> documentation for "T:DOL.AI.Brain.NoveltyPetBrain"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_AI_ABrain">DOL.AI.ABrain</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.AI.Brain.NoveltyPetBrain<br />
**Namespace:**&nbsp;<a href="N_DOL_AI_Brain">DOL.AI.Brain</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class NoveltyPetBrain : ABrain, 
	IControlledBrain
```

**VB**<br />
``` VB
Public Class NoveltyPetBrain
	Inherits ABrain
	Implements IControlledBrain
```

**C++**<br />
``` C++
public ref class NoveltyPetBrain : public ABrain, 
	IControlledBrain
```

**F#**<br />
``` F#
type NoveltyPetBrain =  
    class
        inherit ABrain
        interface IControlledBrain
    end
```

The NoveltyPetBrain type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain__ctor">NoveltyPetBrain</a></td><td>
Initializes a new instance of the NoveltyPetBrain class</td></tr></table>&nbsp;
<a href="#noveltypetbrain-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_Brain_NoveltyPetBrain_AggressionState">AggressionState</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_ABrain_Body">Body</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_ABrain_CastInterval">CastInterval</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_ABrain_IsActive">IsActive</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_Brain_NoveltyPetBrain_IsMainPet">IsMainPet</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_Brain_NoveltyPetBrain_Owner">Owner</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_Brain_NoveltyPetBrain_ThinkInterval">ThinkInterval</a></td><td> (Overrides <a href="P_DOL_AI_ABrain_ThinkInterval">ABrain.ThinkInterval</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_Brain_NoveltyPetBrain_WalkState">WalkState</a></td><td /></tr></table>&nbsp;
<a href="#noveltypetbrain-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain_Attack">Attack</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_ABrain_BrainTimerCallback">BrainTimerCallback</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain_ComeHere">ComeHere</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain_Follow">Follow</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain_FollowOwner">FollowOwner</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain_GetLivingOwner">GetLivingOwner</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain_GetNPCOwner">GetNPCOwner</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain_GetPlayerOwner">GetPlayerOwner</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain_Goto">Goto</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_ABrain_Notify">Notify</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain_SetAggressionState">SetAggressionState</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_ABrain_Start">Start</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain_Stay">Stay</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_ABrain_Stop">Stop</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain_Think">Think</a></td><td> (Overrides <a href="M_DOL_AI_ABrain_Think">ABrain.Think()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_ABrain_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_NoveltyPetBrain_UpdatePetWindow">UpdatePetWindow</a></td><td /></tr></table>&nbsp;
<a href="#noveltypetbrain-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_AI_Brain_NoveltyPetBrain_HAS_PET">HAS_PET</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_AI_ABrain_m_body">m_body</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr></table>&nbsp;
<a href="#noveltypetbrain-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_AI_Brain">DOL.AI.Brain Namespace</a><br />