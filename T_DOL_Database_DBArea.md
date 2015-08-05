# DBArea Class
 

\[Missing <summary> documentation for "T:DOL.Database.DBArea"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_Database_DataObject">DOL.Database.DataObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.Database.DBArea<br />
**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[DataTable(TableName = "Area")]
public class DBArea : DataObject
```

**VB**<br />
``` VB
<DataTable(TableName := "Area")>
Public Class DBArea
	Inherits DataObject
```

**C++**<br />
``` C++
[DataTable(TableName = L"Area")]
public ref class DBArea : public DataObject
```

**F#**<br />
``` F#
[<DataTable(TableName = "Area")>]
type DBArea =  
    class
        inherit DataObject
    end
```

The DBArea type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DBArea__ctor">DBArea</a></td><td>
Initializes a new instance of the DBArea class</td></tr></table>&nbsp;
<a href="#dbarea-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_AllowAdd">AllowAdd</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_AllowDelete">AllowDelete</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBArea_CanBroadcast">CanBroadcast</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBArea_CheckLOS">CheckLOS</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBArea_ClassType">ClassType</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBArea_Description">Description</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_Dirty">Dirty</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_IsDeleted">IsDeleted</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_IsPersisted">IsPersisted</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_LastTimeRowUpdated">LastTimeRowUpdated</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_ObjectId">ObjectId</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBArea_Points">Points</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBArea_Radius">Radius</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBArea_Region">Region</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBArea_Sound">Sound</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_TableName">TableName</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBArea_TranslationId">TranslationId</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_UsesPreCaching">UsesPreCaching</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBArea_X">X</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBArea_Y">Y</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBArea_Z">Z</a></td><td /></tr></table>&nbsp;
<a href="#dbarea-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DataObject_Clone">Clone</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DataObject_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr></table>&nbsp;
<a href="#dbarea-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_Database">DOL.Database Namespace</a><br />