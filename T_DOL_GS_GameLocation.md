# GameLocation Class
 

\[Missing <summary> documentation for "T:DOL.GS.GameLocation"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_Point2D">DOL.GS.Point2D</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Point3D">DOL.GS.Point3D</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.GameLocation<br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class GameLocation : Point3D, 
	IGameLocation, IPoint3D, IPoint2D
```

**VB**<br />
``` VB
Public Class GameLocation
	Inherits Point3D
	Implements IGameLocation, IPoint3D, IPoint2D
```

**C++**<br />
``` C++
public ref class GameLocation : public Point3D, 
	IGameLocation, IPoint3D, IPoint2D
```

**F#**<br />
``` F#
type GameLocation =  
    class
        inherit Point3D
        interface IGameLocation
        interface IPoint3D
        interface IPoint2D
    end
```

The GameLocation type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLocation__ctor">GameLocation(String, UInt16, Int32, Int32, Int32)</a></td><td>
Initializes a new instance of the GameLocation class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLocation__ctor_1">GameLocation(String, UInt16, Int32, Int32, Int32, UInt16)</a></td><td>
Initializes a new instance of the GameLocation class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLocation__ctor_2">GameLocation(String, UInt16, UInt16, Int32, Int32, Int32, UInt16)</a></td><td>
Initializes a new instance of the GameLocation class</td></tr></table>&nbsp;
<a href="#gamelocation-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameLocation_Heading">Heading</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameLocation_Name">Name</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_GameLocation_RegionID">RegionID</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Point2D_X">X</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Point2D_Y">Y</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Point3D_Z">Z</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr></table>&nbsp;
<a href="#gamelocation-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point3D_Clear">Clear</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_GameLocation_ConvertGlobalXToLocalX">ConvertGlobalXToLocalX</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_GameLocation_ConvertGlobalYToLocalY">ConvertGlobalYToLocalY</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_GameLocation_ConvertLocalXToGlobalX">ConvertLocalXToGlobalX</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_GameLocation_ConvertLocalYToGlobalY">ConvertLocalYToGlobalY</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_GameLocation_GetDistance">GetDistance(IGameLocation)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point2D_GetDistance">GetDistance(IPoint2D)</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_GameLocation_GetDistance_1">GetDistance(Int32, Int32, Int32, Int32, Int32, Int32, Int32, Int32)</a></td><td> **Obsolete. **</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point3D_GetDistanceTo">GetDistanceTo(IPoint3D)</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point3D_GetDistanceTo_1">GetDistanceTo(IPoint3D, Double)</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point2D_GetHeading">GetHeading</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point2D_GetPointFromHeading">GetPointFromHeading</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point2D_IsWithinRadius">IsWithinRadius(IPoint2D, Int32)</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point3D_IsWithinRadius">IsWithinRadius(IPoint3D, Int32)</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point3D_IsWithinRadius_1">IsWithinRadius(IPoint3D, Int32, Boolean)</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Point3D_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr></table>&nbsp;
<a href="#gamelocation-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_GameLocation_m_heading">m_heading</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_GameLocation_m_name">m_name</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_GameLocation_m_regionId">m_regionId</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Point2D_m_x">m_x</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Point2D_m_y">m_y</a></td><td> (Inherited from <a href="T_DOL_GS_Point2D">Point2D</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Point3D_m_z">m_z</a></td><td> (Inherited from <a href="T_DOL_GS_Point3D">Point3D</a>.)</td></tr></table>&nbsp;
<a href="#gamelocation-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />