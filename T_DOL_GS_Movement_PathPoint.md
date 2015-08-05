# PathPoint Class
 

\[Missing <summary> documentation for "T:DOL.GS.Movement.PathPoint"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Point2D">DOL.GS.Point2D</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Point3D">DOL.GS.Point3D</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Movement.PathPoint<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Movement">DOL.GS.Movement</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class PathPoint : Point3D
```

**VB**<br />
``` VB
Public Class PathPoint
	Inherits Point3D
```

**C++**<br />
``` C++
public ref class PathPoint : public Point3D
```

**F#**<br />
``` F#
type PathPoint =  
    class
        inherit Point3D
    end
```

The PathPoint type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Movement_PathPoint__ctor">PathPoint(PathPoint)</a></td><td>
Initializes a new instance of the PathPoint class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Movement_PathPoint__ctor_1">PathPoint(Point3D, Int32, ePathType)</a></td><td>
Initializes a new instance of the PathPoint class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Movement_PathPoint__ctor_2">PathPoint(Int32, Int32, Int32, Int32, ePathType)</a></td><td>
Initializes a new instance of the PathPoint class</td></tr></table>&nbsp;
<a href="#pathpoint-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Movement_PathPoint_FiredFlag">FiredFlag</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Movement_PathPoint_MaxSpeed">MaxSpeed</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Movement_PathPoint_Next">Next</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Movement_PathPoint_Prev">Prev</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Movement_PathPoint_Type">Type</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Movement_PathPoint_WaitTime">WaitTime</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Point2D_X">X</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Point2D_Y">Y</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Point3D_Z">Z</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr></table>&nbsp;
<a href="#pathpoint-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point3D_Clear">Clear</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point2D_GetDistance">GetDistance</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point3D_GetDistanceTo">GetDistanceTo(IPoint3D)</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point3D_GetDistanceTo_1">GetDistanceTo(IPoint3D, Double)</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point2D_GetHeading">GetHeading</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point2D_GetPointFromHeading">GetPointFromHeading</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point2D_IsWithinRadius">IsWithinRadius(IPoint2D, Int32)</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point3D_IsWithinRadius">IsWithinRadius(IPoint3D, Int32)</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point3D_IsWithinRadius_1">IsWithinRadius(IPoint3D, Int32, Boolean)</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point3D_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr></table>&nbsp;
<a href="#pathpoint-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Movement_PathPoint_m_flag">m_flag</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Movement_PathPoint_m_maxspeed">m_maxspeed</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Movement_PathPoint_m_next">m_next</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Movement_PathPoint_m_prev">m_prev</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Movement_PathPoint_m_type">m_type</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Movement_PathPoint_m_waitTime">m_waitTime</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Point2D_m_x">m_x</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Point2D_m_y">m_y</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Point3D_m_z">m_z</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr></table>&nbsp;
<a href="#pathpoint-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Movement">DOL.GS.Movement Namespace</a><br />