# ObjectDatabase.GetObjectCount(*TObject*) Method (String)
 

\[Missing <summary> documentation for "M:DOL.Database.ObjectDatabase.GetObjectCount``1(System.String)"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
public int GetObjectCount<TObject>(
	string whereExpression
)
where TObject : DataObject

```

**VB**<br />
``` VB
Public Function GetObjectCount(Of TObject As DataObject) ( 
	whereExpression As String
) As Integer
```

**C++**<br />
``` C++
public:
generic<typename TObject>
where TObject : DataObject
virtual int GetObjectCount(
	String^ whereExpression
) sealed
```

**F#**<br />
``` F#
abstract GetObjectCount : 
        whereExpression : string -> int  when 'TObject : DataObject
override GetObjectCount : 
        whereExpression : string -> int  when 'TObject : DataObject
```


#### Parameters
&nbsp;<dl><dt>whereExpression</dt><dd>Type: System.String<br />\[Missing <param name="whereExpression"/> documentation for "M:DOL.Database.ObjectDatabase.GetObjectCount``1(System.String)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TObject</dt><dd>\[Missing <typeparam name="TObject"/> documentation for "M:DOL.Database.ObjectDatabase.GetObjectCount``1(System.String)"\]</dd></dl>

#### Return Value
Type: Int32<br />\[Missing <returns> documentation for "M:DOL.Database.ObjectDatabase.GetObjectCount``1(System.String)"\]

#### Implements
<a href="M_DOL_Database_IObjectDatabase_GetObjectCount__1_1">IObjectDatabase.GetObjectCount(TObject)(String)</a><br />

## See Also


#### Reference
<a href="T_DOL_Database_ObjectDatabase">ObjectDatabase Class</a><br /><a href="Overload_DOL_Database_ObjectDatabase_GetObjectCount">GetObjectCount Overload</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />