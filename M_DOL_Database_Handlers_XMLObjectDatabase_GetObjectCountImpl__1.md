# XMLObjectDatabase.GetObjectCountImpl(*TObject*) Method 
 

\[Missing <summary> documentation for "M:DOL.Database.Handlers.XMLObjectDatabase.GetObjectCountImpl``1(System.String)"\]

**Namespace:**&nbsp;<a href="N_DOL_Database_Handlers">DOL.Database.Handlers</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
protected override int GetObjectCountImpl<TObject>(
	string whereExpression
)
where TObject : DataObject

```

**VB**<br />
``` VB
Protected Overrides Function GetObjectCountImpl(Of TObject As DataObject) ( 
	whereExpression As String
) As Integer
```

**C++**<br />
``` C++
protected:
generic<typename TObject>
where TObject : DataObject
virtual int GetObjectCountImpl(
	String^ whereExpression
) override
```

**F#**<br />
``` F#
abstract GetObjectCountImpl : 
        whereExpression : string -> int  when 'TObject : DataObject
override GetObjectCountImpl : 
        whereExpression : string -> int  when 'TObject : DataObject
```


#### Parameters
&nbsp;<dl><dt>whereExpression</dt><dd>Type: System.String<br />\[Missing <param name="whereExpression"/> documentation for "M:DOL.Database.Handlers.XMLObjectDatabase.GetObjectCountImpl``1(System.String)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TObject</dt><dd>\[Missing <typeparam name="TObject"/> documentation for "M:DOL.Database.Handlers.XMLObjectDatabase.GetObjectCountImpl``1(System.String)"\]</dd></dl>

#### Return Value
Type: Int32<br />\[Missing <returns> documentation for "M:DOL.Database.Handlers.XMLObjectDatabase.GetObjectCountImpl``1(System.String)"\]

## See Also


#### Reference
<a href="T_DOL_Database_Handlers_XMLObjectDatabase">XMLObjectDatabase Class</a><br /><a href="N_DOL_Database_Handlers">DOL.Database.Handlers Namespace</a><br />