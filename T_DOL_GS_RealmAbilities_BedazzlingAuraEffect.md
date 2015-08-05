# BedazzlingAuraEffect Class
 

\[Missing <summary> documentation for "T:DOL.GS.RealmAbilities.BedazzlingAuraEffect"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Effects_StaticEffect">DOL.GS.Effects.StaticEffect</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Effects_TimedEffect">DOL.GS.Effects.TimedEffect</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.RealmAbilities.BedazzlingAuraEffect<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_RealmAbilities">DOL.GS.RealmAbilities</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class BedazzlingAuraEffect : TimedEffect, 
	IGameEffect
```

**VB**<br />
``` VB
Public Class BedazzlingAuraEffect
	Inherits TimedEffect
	Implements IGameEffect
```

**C++**<br />
``` C++
public ref class BedazzlingAuraEffect : public TimedEffect, 
	IGameEffect
```

**F#**<br />
``` F#
type BedazzlingAuraEffect =  
    class
        inherit TimedEffect
        interface IGameEffect
    end
```

The BedazzlingAuraEffect type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RealmAbilities_BedazzlingAuraEffect__ctor">BedazzlingAuraEffect</a></td><td>
Initializes a new instance of the BedazzlingAuraEffect class</td></tr></table>&nbsp;
<a href="#bedazzlingauraeffect-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_RealmAbilities_BedazzlingAuraEffect_DelveInfo">DelveInfo</a></td><td> (Overrides <a href="P_DOL_GS_Effects_TimedEffect_DelveInfo">TimedEffect.DelveInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_StaticEffect_HasNegativeEffect">HasNegativeEffect</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_RealmAbilities_BedazzlingAuraEffect_Icon">Icon</a></td><td> (Overrides <a href="P_DOL_GS_Effects_StaticEffect_Icon">StaticEffect.Icon</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_StaticEffect_InternalID">InternalID</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_RealmAbilities_BedazzlingAuraEffect_Name">Name</a></td><td> (Overrides <a href="P_DOL_GS_Effects_StaticEffect_Name">StaticEffect.Name</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_StaticEffect_Owner">Owner</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_TimedEffect_RemainingTime">RemainingTime</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_TimedEffect">TimedEffect</a>.)</td></tr></table>&nbsp;
<a href="#bedazzlingauraeffect-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_StaticEffect_Cancel">Cancel</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Effects_TimedEffect_ExpiredCallback">ExpiredCallback</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_TimedEffect">TimedEffect</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_StaticEffect_getSavedEffect">getSavedEffect</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_RealmAbilities_BedazzlingAuraEffect_PlayerLeftWorld">PlayerLeftWorld</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_TimedEffect_Start">Start(GameLiving)</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_TimedEffect">TimedEffect</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RealmAbilities_BedazzlingAuraEffect_Start">Start(GameLiving, Int32)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_RealmAbilities_BedazzlingAuraEffect_Stop">Stop</a></td><td> (Overrides <a href="M_DOL_GS_Effects_TimedEffect_Stop">TimedEffect.Stop()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#bedazzlingauraeffect-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_TimedEffect_m_duration">m_duration</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_TimedEffect">TimedEffect</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_TimedEffect_m_expireTimer">m_expireTimer</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_TimedEffect">TimedEffect</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_StaticEffect_m_owner">m_owner</a></td><td> (Inherited from <a href="T_DOL_GS_Effects_StaticEffect">StaticEffect</a>.)</td></tr></table>&nbsp;
<a href="#bedazzlingauraeffect-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_RealmAbilities">DOL.GS.RealmAbilities Namespace</a><br />