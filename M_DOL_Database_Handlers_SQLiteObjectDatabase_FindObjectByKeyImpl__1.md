# SQLiteObjectDatabase.FindObjectByKeyImpl(*TObject*) Method (Object)
 

\[Missing <summary> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.FindObjectByKeyImpl``1(System.Object)"\]

**Namespace:**&nbsp;<a href="N_DOL_Database_Handlers">DOL.Database.Handlers</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
protected override TObject FindObjectByKeyImpl<TObject>(
	Object key
)
where TObject : DataObject

```

**VB**<br />
``` VB
Protected Overrides Function FindObjectByKeyImpl(Of TObject As DataObject) ( 
	key As Object
) As TObject
```

**C++**<br />
``` C++
protected:
generic<typename TObject>
where TObject : DataObject
virtual TObject FindObjectByKeyImpl(
	Object^ key
) override
```

**F#**<br />
``` F#
abstract FindObjectByKeyImpl : 
        key : Object -> 'TObject  when 'TObject : DataObject
override FindObjectByKeyImpl : 
        key : Object -> 'TObject  when 'TObject : DataObject
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: System.Object<br />\[Missing <param name="key"/> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.FindObjectByKeyImpl``1(System.Object)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TObject</dt><dd>\[Missing <typeparam name="TObject"/> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.FindObjectByKeyImpl``1(System.Object)"\]</dd></dl>

#### Return Value
Type: *TObject*<br />\[Missing <returns> documentation for "M:DOL.Database.Handlers.SQLiteObjectDatabase.FindObjectByKeyImpl``1(System.Object)"\]

## See Also


#### Reference
<a href="T_DOL_Database_Handlers_SQLiteObjectDatabase">SQLiteObjectDatabase Class</a><br /><a href="Overload_DOL_Database_Handlers_SQLiteObjectDatabase_FindObjectByKeyImpl">FindObjectByKeyImpl Overload</a><br /><a href="N_DOL_Database_Handlers">DOL.Database.Handlers Namespace</a><br />