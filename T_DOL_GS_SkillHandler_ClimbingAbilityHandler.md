# ClimbingAbilityHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.SkillHandler.ClimbingAbilityHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_SpellCastingAbilityHandler">DOL.GS.SkillHandler.SpellCastingAbilityHandler</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.SkillHandler.ClimbingAbilityHandler<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_SkillHandler">DOL.GS.SkillHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
[SkillHandlerAttribute("Climbing Spikes")]
public class ClimbingAbilityHandler : SpellCastingAbilityHandler
```

**VB**<br />
``` VB
<SkillHandlerAttribute("Climbing Spikes")>
Public Class ClimbingAbilityHandler
	Inherits SpellCastingAbilityHandler
```

**C++**<br />
``` C++
[SkillHandlerAttribute(L"Climbing Spikes")]
public ref class ClimbingAbilityHandler : public SpellCastingAbilityHandler
```

**F#**<br />
``` F#
[<SkillHandlerAttribute("Climbing Spikes")>]
type ClimbingAbilityHandler =  
    class
        inherit SpellCastingAbilityHandler
    end
```

The ClimbingAbilityHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_SkillHandler_ClimbingAbilityHandler__cctor">ClimbingAbilityHandler</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SkillHandler_ClimbingAbilityHandler__ctor">ClimbingAbilityHandler</a></td><td>
Initializes a new instance of the ClimbingAbilityHandler class</td></tr></table>&nbsp;
<a href="#climbingabilityhandler-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_SpellCastingAbilityHandler_Ability">Ability</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_SpellCastingAbilityHandler">SpellCastingAbilityHandler</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_ClimbingAbilityHandler_Preconditions">Preconditions</a></td><td> (Overrides <a href="P_DOL_GS_SkillHandler_SpellCastingAbilityHandler_Preconditions">SpellCastingAbilityHandler.Preconditions</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_SpellCastingAbilityHandler_Spell">Spell</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_SpellCastingAbilityHandler">SpellCastingAbilityHandler</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_ClimbingAbilityHandler_SpellID">SpellID</a></td><td> (Overrides <a href="P_DOL_GS_SkillHandler_SpellCastingAbilityHandler_SpellID">SpellCastingAbilityHandler.SpellID</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_SpellCastingAbilityHandler_SpellLine">SpellLine</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_SpellCastingAbilityHandler">SpellCastingAbilityHandler</a>.)</td></tr></table>&nbsp;
<a href="#climbingabilityhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SkillHandler_SpellCastingAbilityHandler_CheckPreconditions">CheckPreconditions</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_SpellCastingAbilityHandler">SpellCastingAbilityHandler</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SkillHandler_SpellCastingAbilityHandler_Execute">Execute</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_SpellCastingAbilityHandler">SpellCastingAbilityHandler</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#climbingabilityhandler-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_m_ability">m_ability</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_SpellCastingAbilityHandler">SpellCastingAbilityHandler</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_m_spell">m_spell</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_SpellCastingAbilityHandler">SpellCastingAbilityHandler</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_m_spellLine">m_spellLine</a></td><td> (Inherited from <a href="T_DOL_GS_SkillHandler_SpellCastingAbilityHandler">SpellCastingAbilityHandler</a>.)</td></tr></table>&nbsp;
<a href="#climbingabilityhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_SkillHandler">DOL.GS.SkillHandler Namespace</a><br />