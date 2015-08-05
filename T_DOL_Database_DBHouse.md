# DBHouse Class
 

\[Missing <summary> documentation for "T:DOL.Database.DBHouse"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_Database_DataObject">DOL.Database.DataObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.Database.DBHouse<br />
**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[DataTable(TableName = "DBHouse")]
public class DBHouse : DataObject
```

**VB**<br />
``` VB
<DataTable(TableName := "DBHouse")>
Public Class DBHouse
	Inherits DataObject
```

**C++**<br />
``` C++
[DataTable(TableName = L"DBHouse")]
public ref class DBHouse : public DataObject
```

**F#**<br />
``` F#
[<DataTable(TableName = "DBHouse")>]
type DBHouse =  
    class
        inherit DataObject
    end
```

The DBHouse type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DBHouse__ctor">DBHouse</a></td><td>
Initializes a new instance of the DBHouse class</td></tr></table>&nbsp;
<a href="#dbhouse-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_AllowAdd">AllowAdd</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_AllowDelete">AllowDelete</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_CreationTime">CreationTime</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_Dirty">Dirty</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_DoorMaterial">DoorMaterial</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_Emblem">Emblem</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_GuildHouse">GuildHouse</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_GuildName">GuildName</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_HasConsignment">HasConsignment</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_Heading">Heading</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_HouseNumber">HouseNumber</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_IndoorGuildBanner">IndoorGuildBanner</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_IndoorGuildShield">IndoorGuildShield</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_IsDeleted">IsDeleted</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_IsPersisted">IsPersisted</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_KeptMoney">KeptMoney</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_LastPaid">LastPaid</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_LastTimeRowUpdated">LastTimeRowUpdated</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_Model">Model</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_Name">Name</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_NoPurge">NoPurge</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_ObjectId">ObjectId</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_OutdoorGuildBanner">OutdoorGuildBanner</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_OutdoorGuildShield">OutdoorGuildShield</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_OwnerID">OwnerID</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_Porch">Porch</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_PorchMaterial">PorchMaterial</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_PorchRoofColor">PorchRoofColor</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_RegionID">RegionID</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_RoofMaterial">RoofMaterial</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_Rug1Color">Rug1Color</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_Rug2Color">Rug2Color</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_Rug3Color">Rug3Color</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_Rug4Color">Rug4Color</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_TableName">TableName</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_TrussMaterial">TrussMaterial</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_UsesPreCaching">UsesPreCaching</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_WallMaterial">WallMaterial</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_WindowMaterial">WindowMaterial</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_X">X</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_Y">Y</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBHouse_Z">Z</a></td><td /></tr></table>&nbsp;
<a href="#dbhouse-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DataObject_Clone">Clone</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DataObject_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr></table>&nbsp;
<a href="#dbhouse-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_Database">DOL.Database Namespace</a><br />