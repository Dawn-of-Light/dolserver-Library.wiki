# GameSpellEffect Class
 

\[Missing <summary> documentation for "T:DOL.GS.Effects.GameSpellEffect"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.Effects.GameSpellEffect<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Effects_FacilitatePainworkingEffect">DOL.GS.Effects.FacilitatePainworkingEffect</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Effects_FocusShellEffect">DOL.GS.Effects.FocusShellEffect</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Effects_GameSpellAndImmunityEffect">DOL.GS.Effects.GameSpellAndImmunityEffect</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Effects_UniPortalEffect">DOL.GS.Effects.UniPortalEffect</a><br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Effects">DOL.GS.Effects</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class GameSpellEffect : IGameEffect, 
	IConcentrationEffect
```

**VB**<br />
``` VB
Public Class GameSpellEffect
	Implements IGameEffect, IConcentrationEffect
```

**C++**<br />
``` C++
public ref class GameSpellEffect : IGameEffect, 
	IConcentrationEffect
```

**F#**<br />
``` F#
type GameSpellEffect =  
    class
        interface IGameEffect
        interface IConcentrationEffect
    end
```

The GameSpellEffect type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect__cctor">GameSpellEffect</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect__ctor">GameSpellEffect(ISpellHandler, Int32, Int32)</a></td><td>
Initializes a new instance of the GameSpellEffect class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect__ctor_1">GameSpellEffect(ISpellHandler, Int32, Int32, Double)</a></td><td>
Initializes a new instance of the GameSpellEffect class</td></tr></table>&nbsp;
<a href="#gamespelleffect-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_Concentration">Concentration</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_DelveInfo">DelveInfo</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_Duration">Duration</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_Effectiveness">Effectiveness</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_Icon">Icon</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_ImmunityDuration">ImmunityDuration</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_ImmunityState">ImmunityState</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_InternalID">InternalID</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_IsDisabled">IsDisabled</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_IsExpired">IsExpired</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_Name">Name</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_Owner">Owner</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_OwnerName">OwnerName</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_PulseFreq">PulseFreq</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_RemainingTime">RemainingTime</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_Spell">Spell</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameSpellEffect_SpellHandler">SpellHandler</a></td><td /></tr></table>&nbsp;
<a href="#gamespelleffect-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_AddEffect">AddEffect</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_Cancel">Cancel</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_DisableEffect">DisableEffect</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_EnableEffect">EnableEffect</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_ExpiredCallback">ExpiredCallback</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_getSavedEffect">getSavedEffect</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_Overwrite">Overwrite</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_OverwriteDisabled">OverwriteDisabled</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_PulseCallback">PulseCallback</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_RemoveEffect">RemoveEffect</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_ReplaceEffect">ReplaceEffect</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_RestartTimers">RestartTimers</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_Start">Start</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_StartDisabled">StartDisabled</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_StartTimers">StartTimers</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_StopTimers">StopTimers</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_ToString">ToString</a></td><td> (Overrides Object.ToString().)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Effects_GameSpellEffect_UpdateEffect">UpdateEffect</a></td><td /></tr></table>&nbsp;
<a href="#gamespelleffect-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameSpellEffect_m_disabled">m_disabled</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameSpellEffect_m_duration">m_duration</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameSpellEffect_m_effectiveness">m_effectiveness</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameSpellEffect_m_expired">m_expired</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameSpellEffect_m_handler">m_handler</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameSpellEffect_m_id">m_id</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameSpellEffect_m_immunityDuration">m_immunityDuration</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameSpellEffect_m_owner">m_owner</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameSpellEffect_m_pulseFreq">m_pulseFreq</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameSpellEffect_m_timer">m_timer</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DOL_GS_Effects_GameSpellEffect_RestoredEffect">RestoredEffect</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_DOL_GS_Effects_GameSpellEffect_RestoreVars">RestoreVars</a></td><td /></tr></table>&nbsp;
<a href="#gamespelleffect-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Effects">DOL.GS.Effects Namespace</a><br />