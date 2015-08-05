# ObjectDatabase.SelectObjectsImpl(*TObject*) Method (String, IsolationLevel)
 

\[Missing <summary> documentation for "M:DOL.Database.ObjectDatabase.SelectObjectsImpl``1(System.String,DOL.Database.Transaction.IsolationLevel)"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
protected abstract IList<TObject> SelectObjectsImpl<TObject>(
	string whereClause,
	IsolationLevel isolation
)
where TObject : DataObject

```

**VB**<br />
``` VB
Protected MustOverride Function SelectObjectsImpl(Of TObject As DataObject) ( 
	whereClause As String,
	isolation As IsolationLevel
) As IList(Of TObject)
```

**C++**<br />
``` C++
protected:
generic<typename TObject>
where TObject : DataObject
virtual IList<TObject>^ SelectObjectsImpl(
	String^ whereClause, 
	IsolationLevel isolation
) abstract
```

**F#**<br />
``` F#
abstract SelectObjectsImpl : 
        whereClause : string * 
        isolation : IsolationLevel -> IList<'TObject>  when 'TObject : DataObject

```


#### Parameters
&nbsp;<dl><dt>whereClause</dt><dd>Type: System.String<br />\[Missing <param name="whereClause"/> documentation for "M:DOL.Database.ObjectDatabase.SelectObjectsImpl``1(System.String,DOL.Database.Transaction.IsolationLevel)"\]</dd><dt>isolation</dt><dd>Type: <a href="T_DOL_Database_Transaction_IsolationLevel">DOL.Database.Transaction.IsolationLevel</a><br />\[Missing <param name="isolation"/> documentation for "M:DOL.Database.ObjectDatabase.SelectObjectsImpl``1(System.String,DOL.Database.Transaction.IsolationLevel)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TObject</dt><dd>\[Missing <typeparam name="TObject"/> documentation for "M:DOL.Database.ObjectDatabase.SelectObjectsImpl``1(System.String,DOL.Database.Transaction.IsolationLevel)"\]</dd></dl>

#### Return Value
Type: IList(*TObject*)<br />\[Missing <returns> documentation for "M:DOL.Database.ObjectDatabase.SelectObjectsImpl``1(System.String,DOL.Database.Transaction.IsolationLevel)"\]

## See Also


#### Reference
<a href="T_DOL_Database_ObjectDatabase">ObjectDatabase Class</a><br /><a href="Overload_DOL_Database_ObjectDatabase_SelectObjectsImpl">SelectObjectsImpl Overload</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />