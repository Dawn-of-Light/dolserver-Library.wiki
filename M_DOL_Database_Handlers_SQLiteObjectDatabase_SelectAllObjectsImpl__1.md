# SQLiteObjectDatabase.SelectAllObjectsImpl(*TObject*) Method 
 

\[Missing <summary> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.SelectAllObjectsImpl``1(DOL.Database.Transaction.IsolationLevel)"\]

**Namespace:**&nbsp;<a href="N_DOL_Database_Handlers">DOL.Database.Handlers</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
protected override IList<TObject> SelectAllObjectsImpl<TObject>(
	IsolationLevel isolation
)
where TObject : DataObject

```

**VB**<br />
``` VB
Protected Overrides Function SelectAllObjectsImpl(Of TObject As DataObject) ( 
	isolation As IsolationLevel
) As IList(Of TObject)
```

**C++**<br />
``` C++
protected:
generic<typename TObject>
where TObject : DataObject
virtual IList<TObject>^ SelectAllObjectsImpl(
	IsolationLevel isolation
) override
```

**F#**<br />
``` F#
abstract SelectAllObjectsImpl : 
        isolation : IsolationLevel -> IList<'TObject>  when 'TObject : DataObject
override SelectAllObjectsImpl : 
        isolation : IsolationLevel -> IList<'TObject>  when 'TObject : DataObject
```


#### Parameters
&nbsp;<dl><dt>isolation</dt><dd>Type: <a href="T_DOL_Database_Transaction_IsolationLevel">DOL.Database.Transaction.IsolationLevel</a><br />\[Missing <param name="isolation"/> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.SelectAllObjectsImpl``1(DOL.Database.Transaction.IsolationLevel)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TObject</dt><dd>\[Missing <typeparam name="TObject"/> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.SelectAllObjectsImpl``1(DOL.Database.Transaction.IsolationLevel)"\]</dd></dl>

#### Return Value
Type: IList(*TObject*)<br />\[Missing <returns> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.SelectAllObjectsImpl``1(DOL.Database.Transaction.IsolationLevel)"\]

## See Also


#### Reference
<a href="T_DOL_Database_Handlers_SQLiteObjectDatabase">SQLiteObjectDatabase Class</a><br /><a href="N_DOL_Database_Handlers">DOL.Database.Handlers Namespace</a><br />