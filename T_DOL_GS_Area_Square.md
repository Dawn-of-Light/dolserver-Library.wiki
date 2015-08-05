# Area.Square Class
 

\[Missing <summary> documentation for "T:DOL.GS.Area.Square"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_AbstractArea">DOL.GS.AbstractArea</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.Area.Square<br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class Square : AbstractArea
```

**VB**<br />
``` VB
Public Class Square
	Inherits AbstractArea
```

**C++**<br />
``` C++
public ref class Square : public AbstractArea
```

**F#**<br />
``` F#
type Square =  
    class
        inherit AbstractArea
    end
```

The Area.Square type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Area_Square__ctor">Area.Square()</a></td><td>
Initializes a new instance of the Area.Square class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Area_Square__ctor_1">Area.Square(String, Int32, Int32, Int32, Int32)</a></td><td>
Initializes a new instance of the Area.Square class</td></tr></table>&nbsp;
<a href="#area.square-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractArea_CanBroadcast">CanBroadcast</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractArea_CheckLOS">CheckLOS</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractArea_Description">Description</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractArea_DisplayMessage">DisplayMessage</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Area_Square_Height">Height</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractArea_ID">ID</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractArea_IsSafeArea">IsSafeArea</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractArea_Sound">Sound</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractArea_TranslationId">TranslationId</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractArea_TranslationIdentifier">TranslationIdentifier</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Area_Square_Width">Width</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Area_Square_X">X</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Area_Square_Y">Y</a></td><td /></tr></table>&nbsp;
<a href="#area.square-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Area_Square_IsContaining">IsContaining(IPoint3D)</a></td><td> (Overrides <a href="M_DOL_GS_AbstractArea_IsContaining">AbstractArea.IsContaining(IPoint3D)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Area_Square_IsContaining_1">IsContaining(IPoint3D, Boolean)</a></td><td> (Overrides <a href="M_DOL_GS_AbstractArea_IsContaining_1">AbstractArea.IsContaining(IPoint3D, Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Area_Square_IsContaining_2">IsContaining(Int32, Int32, Int32)</a></td><td> (Overrides <a href="M_DOL_GS_AbstractArea_IsContaining_2">AbstractArea.IsContaining(Int32, Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Area_Square_IsContaining_3">IsContaining(Int32, Int32, Int32, Boolean)</a></td><td> (Overrides <a href="M_DOL_GS_AbstractArea_IsContaining_3">AbstractArea.IsContaining(Int32, Int32, Int32, Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Area_Square_IsIntersectingZone">IsIntersectingZone</a></td><td> (Overrides <a href="M_DOL_GS_AbstractArea_IsIntersectingZone">AbstractArea.IsIntersectingZone(Zone)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Area_Square_LoadFromDatabase">LoadFromDatabase</a></td><td> (Overrides <a href="M_DOL_GS_AbstractArea_LoadFromDatabase">AbstractArea.LoadFromDatabase(DBArea)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractArea_OnPlayerEnter">OnPlayerEnter</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractArea_OnPlayerLeave">OnPlayerLeave</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractArea_RegisterPlayerEnter">RegisterPlayerEnter</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractArea_RegisterPlayerLeave">RegisterPlayerLeave</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractArea_UnRegisterPlayerEnter">UnRegisterPlayerEnter</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractArea_UnRegisterPlayerLeave">UnRegisterPlayerLeave</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr></table>&nbsp;
<a href="#area.square-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_AbstractArea_m_canBroadcast">m_canBroadcast</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_AbstractArea_m_checkLOS">m_checkLOS</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_AbstractArea_m_dbArea">m_dbArea</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_AbstractArea_m_Description">m_Description</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_AbstractArea_m_displayMessage">m_displayMessage</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Area_Square_m_Height">m_Height</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_AbstractArea_m_ID">m_ID</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_AbstractArea_m_safeArea">m_safeArea</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_AbstractArea_m_sound">m_sound</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_AbstractArea_m_translationId">m_translationId</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractArea">AbstractArea</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Area_Square_m_Width">m_Width</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Area_Square_m_X">m_X</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Area_Square_m_Y">m_Y</a></td><td /></tr></table>&nbsp;
<a href="#area.square-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />