# ObjectDatabase.SelectAllObjects(*TObject*) Method (IsolationLevel)
 

\[Missing <summary> documentation for "M:DOL.Database.ObjectDatabase.SelectAllObjects``1(DOL.Database.Transaction.IsolationLevel)"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
public IList<TObject> SelectAllObjects<TObject>(
	IsolationLevel isolation
)
where TObject : DataObject

```

**VB**<br />
``` VB
Public Function SelectAllObjects(Of TObject As DataObject) ( 
	isolation As IsolationLevel
) As IList(Of TObject)
```

**C++**<br />
``` C++
public:
generic<typename TObject>
where TObject : DataObject
virtual IList<TObject>^ SelectAllObjects(
	IsolationLevel isolation
) sealed
```

**F#**<br />
``` F#
abstract SelectAllObjects : 
        isolation : IsolationLevel -> IList<'TObject>  when 'TObject : DataObject
override SelectAllObjects : 
        isolation : IsolationLevel -> IList<'TObject>  when 'TObject : DataObject
```


#### Parameters
&nbsp;<dl><dt>isolation</dt><dd>Type: <a href="T_DOL_Database_Transaction_IsolationLevel">DOL.Database.Transaction.IsolationLevel</a><br />\[Missing <param name="isolation"/> documentation for "M:DOL.Database.ObjectDatabase.SelectAllObjects``1(DOL.Database.Transaction.IsolationLevel)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TObject</dt><dd>\[Missing <typeparam name="TObject"/> documentation for "M:DOL.Database.ObjectDatabase.SelectAllObjects``1(DOL.Database.Transaction.IsolationLevel)"\]</dd></dl>

#### Return Value
Type: IList(*TObject*)<br />\[Missing <returns> documentation for "M:DOL.Database.ObjectDatabase.SelectAllObjects``1(DOL.Database.Transaction.IsolationLevel)"\]

#### Implements
<a href="M_DOL_Database_IObjectDatabase_SelectAllObjects__1_1">IObjectDatabase.SelectAllObjects(TObject)(IsolationLevel)</a><br />

## See Also


#### Reference
<a href="T_DOL_Database_ObjectDatabase">ObjectDatabase Class</a><br /><a href="Overload_DOL_Database_ObjectDatabase_SelectAllObjects">SelectAllObjects Overload</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />