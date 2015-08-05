# SQLiteObjectDatabase.SelectObjectsImpl Method (Type, String, IsolationLevel)
 

\[Missing <summary> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.SelectObjectsImpl(System.Type,System.String,DOL.Database.Transaction.IsolationLevel)"\]

**Namespace:**&nbsp;<a href="N_DOL_Database_Handlers">DOL.Database.Handlers</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
protected override DataObject[] SelectObjectsImpl(
	Type objectType,
	string whereClause,
	IsolationLevel isolation
)
```

**VB**<br />
``` VB
Protected Overrides Function SelectObjectsImpl ( 
	objectType As Type,
	whereClause As String,
	isolation As IsolationLevel
) As DataObject()
```

**C++**<br />
``` C++
protected:
virtual array<DataObject^>^ SelectObjectsImpl(
	Type^ objectType, 
	String^ whereClause, 
	IsolationLevel isolation
) override
```

**F#**<br />
``` F#
abstract SelectObjectsImpl : 
        objectType : Type * 
        whereClause : string * 
        isolation : IsolationLevel -> DataObject[] 
override SelectObjectsImpl : 
        objectType : Type * 
        whereClause : string * 
        isolation : IsolationLevel -> DataObject[] 
```


#### Parameters
&nbsp;<dl><dt>objectType</dt><dd>Type: System.Type<br />\[Missing <param name="objectType"/> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.SelectObjectsImpl(System.Type,System.String,DOL.Database.Transaction.IsolationLevel)"\]</dd><dt>whereClause</dt><dd>Type: System.String<br />\[Missing <param name="whereClause"/> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.SelectObjectsImpl(System.Type,System.String,DOL.Database.Transaction.IsolationLevel)"\]</dd><dt>isolation</dt><dd>Type: <a href="T_DOL_Database_Transaction_IsolationLevel">DOL.Database.Transaction.IsolationLevel</a><br />\[Missing <param name="isolation"/> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.SelectObjectsImpl(System.Type,System.String,DOL.Database.Transaction.IsolationLevel)"\]</dd></dl>

#### Return Value
Type: <a href="T_DOL_Database_DataObject">DataObject</a>[]<br />\[Missing <returns> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.SelectObjectsImpl(System.Type,System.String,DOL.Database.Transaction.IsolationLevel)"\]

## See Also


#### Reference
<a href="T_DOL_Database_Handlers_SQLiteObjectDatabase">SQLiteObjectDatabase Class</a><br /><a href="Overload_DOL_Database_Handlers_SQLiteObjectDatabase_SelectObjectsImpl">SelectObjectsImpl Overload</a><br /><a href="N_DOL_Database_Handlers">DOL.Database.Handlers Namespace</a><br />