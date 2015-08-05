# SocialBrain Class
 

\[Missing <summary> documentation for "T:DOL.AI.Brain.SocialBrain"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_AI_ABrain">DOL.AI.ABrain</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_AI_APlayerVicinityBrain">DOL.AI.APlayerVicinityBrain</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_AI_Brain_AggressiveBrain">DOL.AI.Brain.AggressiveBrain</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.AI.Brain.SocialBrain<br />
**Namespace:**&nbsp;<a href="N_DOL_AI_Brain">DOL.AI.Brain</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class SocialBrain : AggressiveBrain
```

**VB**<br />
``` VB
Public Class SocialBrain
	Inherits AggressiveBrain
```

**C++**<br />
``` C++
public ref class SocialBrain : public AggressiveBrain
```

**F#**<br />
``` F#
type SocialBrain =  
    class
        inherit AggressiveBrain
    end
```

The SocialBrain type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_SocialBrain__ctor">SocialBrain</a></td><td>
Initializes a new instance of the SocialBrain class</td></tr></table>&nbsp;
<a href="#socialbrain-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private property](media/privproperty.gif "Private property")</td><td><a href="P_DOL_AI_Brain_AggressiveBrain_Aggression">Aggression</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_Brain_AggressiveBrain_AggressionLevel">AggressionLevel</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_Brain_AggressiveBrain_AggressionRange">AggressionRange</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_DOL_AI_Brain_AggressiveBrain_AttackBehaviour">AttackBehaviour</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_ABrain_Body">Body</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Private property](media/privproperty.gif "Private property")</td><td><a href="P_DOL_AI_Brain_AggressiveBrain_CastingBehaviour">CastingBehaviour</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_ABrain_CastInterval">CastInterval</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_ABrain_IsActive">IsActive</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Private property](media/privproperty.gif "Private property")</td><td><a href="P_DOL_AI_Brain_AggressiveBrain_IsEngaged">IsEngaged</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Private property](media/privproperty.gif "Private property")</td><td><a href="P_DOL_AI_Brain_AggressiveBrain_MeleeBehaviour">MeleeBehaviour</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_DOL_AI_APlayerVicinityBrain_NoPlayersStopDelay">NoPlayersStopDelay</a></td><td> (Inherited from <a href="T_DOL_AI_APlayerVicinityBrain">APlayerVicinityBrain</a>.)</td></tr><tr><td>![Private property](media/privproperty.gif "Private property")</td><td><a href="P_DOL_AI_Brain_AggressiveBrain_PassiveBehaviour">PassiveBehaviour</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_AI_Brain_AggressiveBrain_ThinkInterval">ThinkInterval</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr></table>&nbsp;
<a href="#socialbrain-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_APlayerVicinityBrain_BrainTimerCallback">BrainTimerCallback</a></td><td> (Inherited from <a href="T_DOL_AI_APlayerVicinityBrain">APlayerVicinityBrain</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_EngageOn">EngageOn</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_GetChanceToAggroOn">GetChanceToAggroOn</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_IsEnemy">IsEnemy</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_Notify">Notify</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_OnAttacked">OnAttacked</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_OnDying">OnDying</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_OnEnemyHealed">OnEnemyHealed</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_OnEnemyKilled">OnEnemyKilled</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_OnIdle">OnIdle</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_Brain_SocialBrain_OnLivingAttacked">OnLivingAttacked</a></td><td> (Overrides <a href="M_DOL_AI_Brain_AggressiveBrain_OnLivingAttacked">AggressiveBrain.OnLivingAttacked(GameLiving, GameLiving)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_OnLowHealth">OnLowHealth</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_OnTaunted">OnTaunted</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_PickTarget">PickTarget</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_APlayerVicinityBrain_Start">Start</a></td><td> (Inherited from <a href="T_DOL_AI_APlayerVicinityBrain">APlayerVicinityBrain</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_ABrain_Stop">Stop</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_Brain_AggressiveBrain_Think">Think</a></td><td> (Inherited from <a href="T_DOL_AI_Brain_AggressiveBrain">AggressiveBrain</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_AI_APlayerVicinityBrain_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_AI_APlayerVicinityBrain">APlayerVicinityBrain</a>.)</td></tr></table>&nbsp;
<a href="#socialbrain-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_AI_ABrain_m_body">m_body</a></td><td> (Inherited from <a href="T_DOL_AI_ABrain">ABrain</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_AI_APlayerVicinityBrain_noPlayersStopCountdown">noPlayersStopCountdown</a></td><td> (Inherited from <a href="T_DOL_AI_APlayerVicinityBrain">APlayerVicinityBrain</a>.)</td></tr></table>&nbsp;
<a href="#socialbrain-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_AI_Brain">DOL.AI.Brain Namespace</a><br />