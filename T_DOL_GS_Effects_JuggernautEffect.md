# JuggernautEffect Class
 

\[Missing <summary> documentation for "T:DOL.GS.Effects.JuggernautEffect"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Effects_StaticEffect">DOL.GS.Effects.StaticEffect</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Effects.JuggernautEffect<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Effects">DOL.GS.Effects</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class JuggernautEffect : StaticEffect, 
	IGameEffect
```

**VB**<br />
``` VB
Public Class JuggernautEffect
	Inherits StaticEffect
	Implements IGameEffect
```

**C++**<br />
``` C++
public ref class JuggernautEffect : public StaticEffect, 
	IGameEffect
```

**F#**<br />
``` F#
type JuggernautEffect =  
    class
        inherit StaticEffect
        interface IGameEffect
    end
```

The JuggernautEffect type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_JuggernautEffect__ctor">JuggernautEffect</a></td><td>
Initializes a new instance of the JuggernautEffect class</td></tr></table>&nbsp;
<a href="#juggernauteffect-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_JuggernautEffect_DelveInfo">DelveInfo</a></td><td> (Overrides <a href="P_DOL_GS_Effects_StaticEffect_DelveInfo">StaticEffect.DelveInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_StaticEffect_HasNegativeEffect">HasNegativeEffect</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_JuggernautEffect_Icon">Icon</a></td><td> (Overrides <a href="P_DOL_GS_Effects_StaticEffect_Icon">StaticEffect.Icon</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_StaticEffect_InternalID">InternalID</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_JuggernautEffect_Name">Name</a></td><td> (Overrides <a href="P_DOL_GS_Effects_StaticEffect_Name">StaticEffect.Name</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_StaticEffect_Owner">Owner</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_JuggernautEffect_RemainingTime">RemainingTime</a></td><td> (Overrides <a href="P_DOL_GS_Effects_StaticEffect_RemainingTime">StaticEffect.RemainingTime</a>.)</td></tr></table>&nbsp;
<a href="#juggernauteffect-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_JuggernautEffect_Cancel">Cancel</a></td><td> (Overrides <a href="M_DOL_GS_Effects_StaticEffect_Cancel">StaticEffect.Cancel(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Effects_JuggernautEffect_ExpireCallback">ExpireCallback</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_StaticEffect_getSavedEffect">getSavedEffect</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_StaticEffect_Start">Start(GameLiving)</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_JuggernautEffect_Start">Start(GameLiving, Int32, Byte)</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Effects_JuggernautEffect_StartTimers">StartTimers</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_StaticEffect_Stop">Stop</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Effects_JuggernautEffect_StopTimers">StopTimers</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#juggernauteffect-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_GS_Effects_JuggernautEffect_JUGGERNAUT_CAP_EFFECT">JUGGERNAUT_CAP_EFFECT</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_StaticEffect_m_owner">m_owner</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr></table>&nbsp;
<a href="#juggernauteffect-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Effects">DOL.GS.Effects Namespace</a><br />