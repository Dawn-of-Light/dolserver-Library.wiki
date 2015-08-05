# ISpellHandler Interface
 

\[Missing <summary> documentation for "T:DOL.GS.Spells.ISpellHandler"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Spells">DOL.GS.Spells</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public interface ISpellHandler
```

**VB**<br />
``` VB
Public Interface ISpellHandler
```

**C++**<br />
``` C++
public interface class ISpellHandler
```

**F#**<br />
``` F#
type ISpellHandler =  interface end
```

The ISpellHandler type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_Ability">Ability</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_AllowCoexisting">AllowCoexisting</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_CanQueue">CanQueue</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_Caster">Caster</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_DelveInfo">DelveInfo</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_DelveInfoDepth">DelveInfoDepth</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_HasPositiveEffect">HasPositiveEffect</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_IgnoreDamageCap">IgnoreDamageCap</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_IsCasting">IsCasting</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_IsUnPurgeAble">IsUnPurgeAble</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_LastAttackData">LastAttackData</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_Spell">Spell</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_SpellLine">SpellLine</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_StartReuseTimer">StartReuseTimer</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_UnstealthCasterOnFinish">UnstealthCasterOnFinish</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_UnstealthCasterOnStart">UnstealthCasterOnStart</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ISpellHandler_UseMinVariance">UseMinVariance</a></td><td /></tr></table>&nbsp;
<a href="#ispellhandler-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_CalculateSpellRange">CalculateSpellRange</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_CasterIsAttacked">CasterIsAttacked</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_CasterMoves">CasterMoves</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_CastSpell">CastSpell()</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_CastSpell_2">CastSpell(GameLiving)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_CastSpell_1">CastSpell(InventoryItem)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_CastSpell_3">CastSpell(GameLiving, InventoryItem)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_CheckBeginCast">CheckBeginCast</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_GetSavedEffect">GetSavedEffect</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_InterruptCasting">InterruptCasting</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_IsCancellable">IsCancellable</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_IsCancellableEffectBetter">IsCancellableEffectBetter</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_IsNewEffectBetter">IsNewEffectBetter</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_IsOverwritable">IsOverwritable</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_OnEffectAdd">OnEffectAdd</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_OnEffectExpires">OnEffectExpires</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_OnEffectPulse">OnEffectPulse</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_OnEffectRemove">OnEffectRemove</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_OnEffectRestored">OnEffectRestored</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_OnEffectStart">OnEffectStart</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_OnRestoredEffectExpires">OnRestoredEffectExpires</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_OnSpellPulse">OnSpellPulse</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_PowerCost">PowerCost</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_StartSpell">StartSpell(GameLiving)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_StartSpell_1">StartSpell(GameLiving, InventoryItem)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ISpellHandler_TooltipDelve">TooltipDelve</a></td><td /></tr></table>&nbsp;
<a href="#ispellhandler-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_DOL_GS_Spells_ISpellHandler_CastingCompleteEvent">CastingCompleteEvent</a></td><td /></tr></table>&nbsp;
<a href="#ispellhandler-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Spells">DOL.GS.Spells Namespace</a><br />