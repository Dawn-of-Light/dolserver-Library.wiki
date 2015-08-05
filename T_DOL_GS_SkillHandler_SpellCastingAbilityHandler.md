# SpellCastingAbilityHandler Class
 

\[Missing <summary> documentation for "T:DOL.GS.SkillHandler.SpellCastingAbilityHandler"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.SkillHandler.SpellCastingAbilityHandler<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy" />
**Namespace:**&nbsp;<a href="N_DOL_GS_SkillHandler">DOL.GS.SkillHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class SpellCastingAbilityHandler : IAbilityActionHandler, 
	ISpellCastingAbilityHandler
```

**VB**<br />
``` VB
Public Class SpellCastingAbilityHandler
	Implements IAbilityActionHandler, ISpellCastingAbilityHandler
```

**C++**<br />
``` C++
public ref class SpellCastingAbilityHandler : IAbilityActionHandler, 
	ISpellCastingAbilityHandler
```

**F#**<br />
``` F#
type SpellCastingAbilityHandler =  
    class
        interface IAbilityActionHandler
        interface ISpellCastingAbilityHandler
    end
```

The SpellCastingAbilityHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SkillHandler_SpellCastingAbilityHandler__ctor">SpellCastingAbilityHandler</a></td><td>
Initializes a new instance of the SpellCastingAbilityHandler class</td></tr></table>&nbsp;
<a href="#spellcastingabilityhandler-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_SpellCastingAbilityHandler_Ability">Ability</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_SpellCastingAbilityHandler_Preconditions">Preconditions</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_SpellCastingAbilityHandler_Spell">Spell</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_SpellCastingAbilityHandler_SpellID">SpellID</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_SkillHandler_SpellCastingAbilityHandler_SpellLine">SpellLine</a></td><td /></tr></table>&nbsp;
<a href="#spellcastingabilityhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SkillHandler_SpellCastingAbilityHandler_CheckPreconditions">CheckPreconditions</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_SkillHandler_SpellCastingAbilityHandler_Execute">Execute</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#spellcastingabilityhandler-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_DEAD">DEAD</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_INCOMBAT">INCOMBAT</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_m_ability">m_ability</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_m_spell">m_spell</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_m_spellLine">m_spellLine</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_MEZZED">MEZZED</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_NOTINCOMBAT">NOTINCOMBAT</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_NOTINGROUP">NOTINGROUP</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_SITTING">SITTING</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_STEALTHED">STEALTHED</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_STUNNED">STUNNED</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_SkillHandler_SpellCastingAbilityHandler_TARGET">TARGET</a></td><td /></tr></table>&nbsp;
<a href="#spellcastingabilityhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_SkillHandler">DOL.GS.SkillHandler Namespace</a><br />

## Inheritance HierarchySystem.Object<br />&nbsp;&nbsp;DOL.GS.SkillHandler.SpellCastingAbilityHandler<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_BolsteringRoarAbilityHandler">DOL.GS.SkillHandler.BolsteringRoarAbilityHandler</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_ClimbingAbilityHandler">DOL.GS.SkillHandler.ClimbingAbilityHandler</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_FuryAbilityHandler">DOL.GS.SkillHandler.FuryAbilityHandler</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_MetalGuardAbilityHandler">DOL.GS.SkillHandler.MetalGuardAbilityHandler</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_RampageAbilityHandler">DOL.GS.SkillHandler.RampageAbilityHandler</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_TauntingShoutAbilityHandler">DOL.GS.SkillHandler.TauntingShoutAbilityHandler</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SkillHandler_VampiirBoltAbilityHandler">DOL.GS.SkillHandler.VampiirBoltAbilityHandler</a><br />