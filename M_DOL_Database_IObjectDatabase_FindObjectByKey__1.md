# IObjectDatabase.FindObjectByKey(*TObject*) Method 
 

\[Missing <summary> documentation for "M:DOL.Database.IObjectDatabase.FindObjectByKey``1(System.Object)"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
TObject FindObjectByKey<TObject>(
	Object key
)
where TObject : DataObject

```

**VB**<br />
``` VB
Function FindObjectByKey(Of TObject As DataObject) ( 
	key As Object
) As TObject
```

**C++**<br />
``` C++
generic<typename TObject>
where TObject : DataObject
TObject FindObjectByKey(
	Object^ key
)
```

**F#**<br />
``` F#
abstract FindObjectByKey : 
        key : Object -> 'TObject  when 'TObject : DataObject

```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: System.Object<br />\[Missing <param name="key"/> documentation for "M:DOL.Database.IObjectDatabase.FindObjectByKey``1(System.Object)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TObject</dt><dd>\[Missing <typeparam name="TObject"/> documentation for "M:DOL.Database.IObjectDatabase.FindObjectByKey``1(System.Object)"\]</dd></dl>

#### Return Value
Type: *TObject*<br />\[Missing <returns> documentation for "M:DOL.Database.IObjectDatabase.FindObjectByKey``1(System.Object)"\]

## See Also


#### Reference
<a href="T_DOL_Database_IObjectDatabase">IObjectDatabase Interface</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />