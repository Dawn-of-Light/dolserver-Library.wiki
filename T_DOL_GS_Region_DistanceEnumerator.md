# Region.DistanceEnumerator Class
 

\[Missing <summary> documentation for "T:DOL.GS.Region.DistanceEnumerator"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Region_ObjectEnumerator">DOL.GS.Region.ObjectEnumerator</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Region.DistanceEnumerator<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Region_DoorDistanceEnumerator">DOL.GS.Region.DoorDistanceEnumerator</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Region_ItemDistanceEnumerator">DOL.GS.Region.ItemDistanceEnumerator</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Region_NPCDistanceEnumerator">DOL.GS.Region.NPCDistanceEnumerator</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Region_PlayerDistanceEnumerator">DOL.GS.Region.PlayerDistanceEnumerator</a><br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public abstract class DistanceEnumerator : Region.ObjectEnumerator
```

**VB**<br />
``` VB
Public MustInherit Class DistanceEnumerator
	Inherits Region.ObjectEnumerator
```

**C++**<br />
``` C++
public ref class DistanceEnumerator abstract : public Region.ObjectEnumerator
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type DistanceEnumerator =  
    class
        inherit Region.ObjectEnumerator
    end
```

The Region.DistanceEnumerator type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Region_DistanceEnumerator__ctor">Region.DistanceEnumerator</a></td><td>
Initializes a new instance of the Region.DistanceEnumerator class</td></tr></table>&nbsp;
<a href="#region.distanceenumerator-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Region_ObjectEnumerator_Current">Current</a></td><td> (Inherited from <a href="T_DOL_GS_Region_ObjectEnumerator">Region.ObjectEnumerator</a>.)</td></tr></table>&nbsp;
<a href="#region.distanceenumerator-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Region_ObjectEnumerator_GetEnumerator">GetEnumerator</a></td><td> (Inherited from <a href="T_DOL_GS_Region_ObjectEnumerator">Region.ObjectEnumerator</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Region_ObjectEnumerator_MoveNext">MoveNext</a></td><td> (Inherited from <a href="T_DOL_GS_Region_ObjectEnumerator">Region.ObjectEnumerator</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Region_ObjectEnumerator_Reset">Reset</a></td><td> (Inherited from <a href="T_DOL_GS_Region_ObjectEnumerator">Region.ObjectEnumerator</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#region.distanceenumerator-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Region_ObjectEnumerator_elements">elements</a></td><td> (Inherited from <a href="T_DOL_GS_Region_ObjectEnumerator">Region.ObjectEnumerator</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Region_ObjectEnumerator_m_count">m_count</a></td><td> (Inherited from <a href="T_DOL_GS_Region_ObjectEnumerator">Region.ObjectEnumerator</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Region_ObjectEnumerator_m_current">m_current</a></td><td> (Inherited from <a href="T_DOL_GS_Region_ObjectEnumerator">Region.ObjectEnumerator</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Region_ObjectEnumerator_m_currentObj">m_currentObj</a></td><td> (Inherited from <a href="T_DOL_GS_Region_ObjectEnumerator">Region.ObjectEnumerator</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Region_DistanceEnumerator_m_X">m_X</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Region_DistanceEnumerator_m_Y">m_Y</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Region_DistanceEnumerator_m_Z">m_Z</a></td><td /></tr></table>&nbsp;
<a href="#region.distanceenumerator-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />