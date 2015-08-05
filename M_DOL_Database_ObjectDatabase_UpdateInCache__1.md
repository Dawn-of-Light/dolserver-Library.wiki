# ObjectDatabase.UpdateInCache(*TObject*) Method 
 

\[Missing <summary> documentation for "M:DOL.Database.ObjectDatabase.UpdateInCache``1(System.Object)"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
public bool UpdateInCache<TObject>(
	Object key
)
where TObject : DataObject

```

**VB**<br />
``` VB
Public Function UpdateInCache(Of TObject As DataObject) ( 
	key As Object
) As Boolean
```

**C++**<br />
``` C++
public:
generic<typename TObject>
where TObject : DataObject
virtual bool UpdateInCache(
	Object^ key
) sealed
```

**F#**<br />
``` F#
abstract UpdateInCache : 
        key : Object -> bool  when 'TObject : DataObject
override UpdateInCache : 
        key : Object -> bool  when 'TObject : DataObject
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: System.Object<br />\[Missing <param name="key"/> documentation for "M:DOL.Database.ObjectDatabase.UpdateInCache``1(System.Object)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TObject</dt><dd>\[Missing <typeparam name="TObject"/> documentation for "M:DOL.Database.ObjectDatabase.UpdateInCache``1(System.Object)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.Database.ObjectDatabase.UpdateInCache``1(System.Object)"\]

#### Implements
<a href="M_DOL_Database_IObjectDatabase_UpdateInCache__1">IObjectDatabase.UpdateInCache(TObject)(Object)</a><br />

## See Also


#### Reference
<a href="T_DOL_Database_ObjectDatabase">ObjectDatabase Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />