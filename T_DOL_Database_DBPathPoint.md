# DBPathPoint Class
 

\[Missing <summary> documentation for "T:DOL.Database.DBPathPoint"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_Database_DataObject">DOL.Database.DataObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.Database.DBPathPoint<br />
**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[DataTable(TableName = "PathPoints")]
public class DBPathPoint : DataObject
```

**VB**<br />
``` VB
<DataTable(TableName := "PathPoints")>
Public Class DBPathPoint
	Inherits DataObject
```

**C++**<br />
``` C++
[DataTable(TableName = L"PathPoints")]
public ref class DBPathPoint : public DataObject
```

**F#**<br />
``` F#
[<DataTable(TableName = "PathPoints")>]
type DBPathPoint =  
    class
        inherit DataObject
    end
```

The DBPathPoint type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DBPathPoint__ctor">DBPathPoint()</a></td><td>
Initializes a new instance of the DBPathPoint class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DBPathPoint__ctor_1">DBPathPoint(Int32, Int32, Int32, Int32)</a></td><td>
Initializes a new instance of the DBPathPoint class</td></tr></table>&nbsp;
<a href="#dbpathpoint-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_AllowAdd">AllowAdd</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_AllowDelete">AllowDelete</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_Dirty">Dirty</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_IsDeleted">IsDeleted</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_IsPersisted">IsPersisted</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_LastTimeRowUpdated">LastTimeRowUpdated</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBPathPoint_MaxSpeed">MaxSpeed</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_ObjectId">ObjectId</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBPathPoint_PathID">PathID</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBPathPoint_Step">Step</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_TableName">TableName</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DataObject_UsesPreCaching">UsesPreCaching</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBPathPoint_WaitTime">WaitTime</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBPathPoint_X">X</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBPathPoint_Y">Y</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_Database_DBPathPoint_Z">Z</a></td><td /></tr></table>&nbsp;
<a href="#dbpathpoint-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DataObject_Clone">Clone</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_DataObject_ToString">ToString</a></td><td> (Inherited from <a href="T_DOL_Database_DataObject">DataObject</a>.)</td></tr></table>&nbsp;
<a href="#dbpathpoint-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_DBPathPoint_m_maxspeed">m_maxspeed</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_DBPathPoint_m_pathID">m_pathID</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_DBPathPoint_m_step">m_step</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_DBPathPoint_m_waitTime">m_waitTime</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_DBPathPoint_m_x">m_x</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_DBPathPoint_m_y">m_y</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_DBPathPoint_m_z">m_z</a></td><td /></tr></table>&nbsp;
<a href="#dbpathpoint-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_Database">DOL.Database Namespace</a><br />