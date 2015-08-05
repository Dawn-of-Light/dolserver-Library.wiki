# DBTask Class
 

\[Missing <summary> documentation for "T:DOL.Database.DBTask"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_Database_DataObject">DOL.Database.DataObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.Database.DBTask<br />
**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[DataTable(TableName = "Task")]
public class DBTask : DataObject
```

**VB**<br />
``` VB
<DataTable(TableName := "Task")>
Public Class DBTask
	Inherits DataObject
```

**C++**<br />
``` C++
[DataTable(TableName = L"Task")]
public ref class DBTask : public DataObject
```

**F#**<br />
``` F#
[<DataTable(TableName = "Task")>]
type DBTask =  
    class
        inherit DataObject
    end
```

The DBTask type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DBTask__ctor">DBTask</a></td><td>
Initializes a new instance of the DBTask class</td></tr></table>&nbsp;
<a href="#dbtask-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_AllowAdd">AllowAdd</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_AllowDelete">AllowDelete</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBTask_Character_ID">Character_ID</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBTask_CustomPropertiesString">CustomPropertiesString</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_Dirty">Dirty</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_IsDeleted">IsDeleted</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_IsPersisted">IsPersisted</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_LastTimeRowUpdated">LastTimeRowUpdated</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_ObjectId">ObjectId</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_TableName">TableName</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBTask_TasksDone">TasksDone</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBTask_TaskType">TaskType</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBTask_TimeOut">TimeOut</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_UsesPreCaching">UsesPreCaching</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr></table>&nbsp;
<a href="#dbtask-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DataObject_Clone">Clone</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DataObject_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr></table>&nbsp;
<a href="#dbtask-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_DBTask_m_characterid">m_characterid</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_DBTask_m_customPropertiesString">m_customPropertiesString</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_DBTask_m_TasksDone">m_TasksDone</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_DBTask_m_TaskType">m_TaskType</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_DBTask_m_TimeOut">m_TimeOut</a></td><td /></tr></table>&nbsp;
<a href="#dbtask-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_Database">DOL.Database Namespace</a><br />