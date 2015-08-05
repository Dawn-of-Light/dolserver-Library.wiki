# ObjectDatabase Class
 

\[Missing <summary> documentation for "T:DOL.Database.ObjectDatabase"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.Database.ObjectDatabase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_Database_Handlers_MySQLObjectDatabase">DOL.Database.Handlers.MySQLObjectDatabase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_Database_Handlers_SQLiteObjectDatabase">DOL.Database.Handlers.SQLiteObjectDatabase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_Database_Handlers_XMLObjectDatabase">DOL.Database.Handlers.XMLObjectDatabase</a><br />
**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
public abstract class ObjectDatabase : IObjectDatabase
```

**VB**<br />
``` VB
Public MustInherit Class ObjectDatabase
	Implements IObjectDatabase
```

**C++**<br />
``` C++
public ref class ObjectDatabase abstract : IObjectDatabase
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ObjectDatabase =  
    class
        interface IObjectDatabase
    end
```

The ObjectDatabase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_Database_ObjectDatabase__cctor">ObjectDatabase</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase__ctor">ObjectDatabase</a></td><td>
Initializes a new instance of the ObjectDatabase class</td></tr></table>&nbsp;
<a href="#objectdatabase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_AddObject">AddObject</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_AddObjectImpl">AddObjectImpl</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_DeleteFromCache">DeleteFromCache</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_DeleteObject">DeleteObject</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_DeleteObjectImpl">DeleteObjectImpl</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_DeleteObjectRelations">DeleteObjectRelations</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_Escape">Escape</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_ExecuteNonQuery">ExecuteNonQuery</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_ExecuteNonQueryImpl">ExecuteNonQueryImpl</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_FillLazyObjectRelations">FillLazyObjectRelations</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_FillObjectRelations">FillObjectRelations</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_FillObjectWithRow__1">FillObjectWithRow(TObject)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_FillRowWithObject">FillRowWithObject</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_FindObjectByKey__1">FindObjectByKey(TObject)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_FindObjectByKeyImpl">FindObjectByKeyImpl(Type, Object)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_FindObjectByKeyImpl__1">FindObjectByKeyImpl(TObject)(Object)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_FindRowByKey">FindRowByKey</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_GetBindingInfo">GetBindingInfo</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_GetDataSet">GetDataSet</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_GetObjectCount__1">GetObjectCount(TObject)()</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_GetObjectCount__1_1">GetObjectCount(TObject)(String)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_GetObjectCountImpl__1">GetObjectCountImpl(TObject)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_Database_ObjectDatabase_GetObjectDatabase">GetObjectDatabase</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_GetRelationAttributes">GetRelationAttributes</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_GetTableNameList">GetTableNameList</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_Database_ObjectDatabase_GetTableOrViewName">GetTableOrViewName</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_RegisterDataObject">RegisterDataObject</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_ReloadCache">ReloadCache</a></td><td /></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_Database_ObjectDatabase_ReloadObject">ReloadObject</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_SaveObject">SaveObject</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_SaveObjectImpl">SaveObjectImpl</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_SaveObjectRelations">SaveObjectRelations</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_SelectAllObjects__1">SelectAllObjects(TObject)()</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_SelectAllObjects__1_1">SelectAllObjects(TObject)(IsolationLevel)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_SelectAllObjectsImpl__1">SelectAllObjectsImpl(TObject)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_SelectObject__1">SelectObject(TObject)(String)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_SelectObject__1_1">SelectObject(TObject)(String, IsolationLevel)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_SelectObjects__1">SelectObjects(TObject)(String)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_SelectObjects__1_1">SelectObjects(TObject)(String, IsolationLevel)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_SelectObjectsImpl">SelectObjectsImpl(Type, String, IsolationLevel)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_Database_ObjectDatabase_SelectObjectsImpl__1">SelectObjectsImpl(TObject)(String, IsolationLevel)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_Database_ObjectDatabase_UpdateInCache__1">UpdateInCache(TObject)</a></td><td /></tr></table>&nbsp;
<a href="#objectdatabase-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_ObjectDatabase_Connection">Connection</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Database_ObjectDatabase_Log">Log</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_DOL_Database_ObjectDatabase_Nfi">Nfi</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_Database_ObjectDatabase_TableDatasets">TableDatasets</a></td><td /></tr></table>&nbsp;
<a href="#objectdatabase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_Database">DOL.Database Namespace</a><br />