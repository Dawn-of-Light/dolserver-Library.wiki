# ObjectDatabase.SelectObject(*TObject*) Method (String, IsolationLevel)
 

\[Missing <summary> documentation for "M:DOL.Database.ObjectDatabase.SelectObject``1(System.String,DOL.Database.Transaction.IsolationLevel)"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
public TObject SelectObject<TObject>(
	string whereExpression,
	IsolationLevel isolation
)
where TObject : DataObject

```

**VB**<br />
``` VB
Public Function SelectObject(Of TObject As DataObject) ( 
	whereExpression As String,
	isolation As IsolationLevel
) As TObject
```

**C++**<br />
``` C++
public:
generic<typename TObject>
where TObject : DataObject
virtual TObject SelectObject(
	String^ whereExpression, 
	IsolationLevel isolation
) sealed
```

**F#**<br />
``` F#
abstract SelectObject : 
        whereExpression : string * 
        isolation : IsolationLevel -> 'TObject  when 'TObject : DataObject
override SelectObject : 
        whereExpression : string * 
        isolation : IsolationLevel -> 'TObject  when 'TObject : DataObject
```


#### Parameters
&nbsp;<dl><dt>whereExpression</dt><dd>Type: System.String<br />\[Missing <param name="whereExpression"/> documentation for "M:DOL.Database.ObjectDatabase.SelectObject``1(System.String,DOL.Database.Transaction.IsolationLevel)"\]</dd><dt>isolation</dt><dd>Type: <a href="T_DOL_Database_Transaction_IsolationLevel">DOL.Database.Transaction.IsolationLevel</a><br />\[Missing <param name="isolation"/> documentation for "M:DOL.Database.ObjectDatabase.SelectObject``1(System.String,DOL.Database.Transaction.IsolationLevel)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TObject</dt><dd>\[Missing <typeparam name="TObject"/> documentation for "M:DOL.Database.ObjectDatabase.SelectObject``1(System.String,DOL.Database.Transaction.IsolationLevel)"\]</dd></dl>

#### Return Value
Type: *TObject*<br />\[Missing <returns> documentation for "M:DOL.Database.ObjectDatabase.SelectObject``1(System.String,DOL.Database.Transaction.IsolationLevel)"\]

#### Implements
<a href="M_DOL_Database_IObjectDatabase_SelectObject__1_1">IObjectDatabase.SelectObject(TObject)(String, IsolationLevel)</a><br />

## See Also


#### Reference
<a href="T_DOL_Database_ObjectDatabase">ObjectDatabase Class</a><br /><a href="Overload_DOL_Database_ObjectDatabase_SelectObject">SelectObject Overload</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />