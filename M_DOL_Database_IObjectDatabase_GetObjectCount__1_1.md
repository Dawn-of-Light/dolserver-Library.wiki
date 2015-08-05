# IObjectDatabase.GetObjectCount(*TObject*) Method (String)
 

\[Missing <summary> documentation for "M:DOL.Database.IObjectDatabase.GetObjectCount``1(System.String)"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
int GetObjectCount<TObject>(
	string whereExpression
)
where TObject : DataObject

```

**VB**<br />
``` VB
Function GetObjectCount(Of TObject As DataObject) ( 
	whereExpression As String
) As Integer
```

**C++**<br />
``` C++
generic<typename TObject>
where TObject : DataObject
int GetObjectCount(
	String^ whereExpression
)
```

**F#**<br />
``` F#
abstract GetObjectCount : 
        whereExpression : string -> int  when 'TObject : DataObject

```


#### Parameters
&nbsp;<dl><dt>whereExpression</dt><dd>Type: System.String<br />\[Missing <param name="whereExpression"/> documentation for "M:DOL.Database.IObjectDatabase.GetObjectCount``1(System.String)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TObject</dt><dd>\[Missing <typeparam name="TObject"/> documentation for "M:DOL.Database.IObjectDatabase.GetObjectCount``1(System.String)"\]</dd></dl>

#### Return Value
Type: Int32<br />\[Missing <returns> documentation for "M:DOL.Database.IObjectDatabase.GetObjectCount``1(System.String)"\]

## See Also


#### Reference
<a href="T_DOL_Database_IObjectDatabase">IObjectDatabase Interface</a><br /><a href="Overload_DOL_Database_IObjectDatabase_GetObjectCount">GetObjectCount Overload</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />