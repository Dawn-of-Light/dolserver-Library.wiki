# GameTimer Class
 

\[Missing <summary> documentation for "T:DOL.GS.GameTimer"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.GameTimer<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy" />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public abstract class GameTimer
```

**VB**<br />
``` VB
Public MustInherit Class GameTimer
```

**C++**<br />
``` C++
public ref class GameTimer abstract
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type GameTimer =  class end
```

The GameTimer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_GameTimer__cctor">GameTimer</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer__ctor">GameTimer</a></td><td>
Initializes a new instance of the GameTimer class</td></tr></table>&nbsp;
<a href="#gametimer-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_Interval">Interval</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_IsAlive">IsAlive</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_MaxInterval">MaxInterval</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameTimer_TimeUntilElapsed">TimeUntilElapsed</a></td><td /></tr></table>&nbsp;
<a href="#gametimer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_GameTimer_GetTickCount">GetTickCount</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_GameTimer_OnTick">OnTick</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_Start">Start</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_Stop">Stop</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameTimer_ToString">ToString</a></td><td> (Overrides Object.ToString().)</td></tr></table>&nbsp;
<a href="#gametimer-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameTimer_TIMER_DISABLED">TIMER_DISABLED</a></td><td /></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_GameTimer_TIMER_RESCHEDULED">TIMER_RESCHEDULED</a></td><td /></tr></table>&nbsp;
<a href="#gametimer-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />

## Inheritance HierarchySystem.Object<br />&nbsp;&nbsp;DOL.GS.GameTimer<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_AI_Brain_NecromancerPetBrain_TetherTimer">DOL.AI.Brain.NecromancerPetBrain.TetherTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_BaseInstance_AutoCloseRegionTimer">DOL.GS.BaseInstance.AutoCloseRegionTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_BaseInstance_DelayCloseRegionTimer">DOL.GS.BaseInstance.DelayCloseRegionTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Effects_GameSpellEffect_PulsingEffectTimer">DOL.GS.Effects.GameSpellEffect.PulsingEffectTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_GameDragon_DespawnTimer">DOL.GS.GameDragon.DespawnTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_PermanentDjinn_EmoteTimer">DOL.GS.PermanentDjinn.EmoteTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_RealmAbilities_PurgeAbility_PurgeTimer">DOL.GS.RealmAbilities.PurgeAbility.PurgeTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_RegionAction">DOL.GS.RegionAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_RegionTimer">DOL.GS.RegionTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_RegionTimerAction_1">DOL.GS.RegionTimerAction(T)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Spells_HereticSpeedDecreaseSpellHandler_RestoreSpeedTimer">DOL.GS.Spells.HereticSpeedDecreaseSpellHandler.RestoreSpeedTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Spells_SpellHandler_DelayedCastTimer">DOL.GS.Spells.SpellHandler.DelayedCastTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Spells_UnbreakableSpeedDecreaseSpellHandler_RestoreSpeedTimer">DOL.GS.Spells.UnbreakableSpeedDecreaseSpellHandler.RestoreSpeedTimer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SummonedDjinn_SummonTimer">DOL.GS.SummonedDjinn.SummonTimer</a><br />