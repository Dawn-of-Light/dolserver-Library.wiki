# ObjectDatabase.SelectAllObjects(*TObject*) Method 
 

\[Missing <summary> documentation for "M:DOL.Database.ObjectDatabase.SelectAllObjects``1"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
public IList<TObject> SelectAllObjects<TObject>()
where TObject : DataObject

```

**VB**<br />
``` VB
Public Function SelectAllObjects(Of TObject As DataObject) As IList(Of TObject)
```

**C++**<br />
``` C++
public:
generic<typename TObject>
where TObject : DataObject
virtual IList<TObject>^ SelectAllObjects() sealed
```

**F#**<br />
``` F#
abstract SelectAllObjects : unit -> IList<'TObject>  when 'TObject : DataObject
override SelectAllObjects : unit -> IList<'TObject>  when 'TObject : DataObject
```


#### Type Parameters
&nbsp;<dl><dt>TObject</dt><dd>\[Missing <typeparam name="TObject"/> documentation for "M:DOL.Database.ObjectDatabase.SelectAllObjects``1"\]</dd></dl>

#### Return Value
Type: IList(*TObject*)<br />\[Missing <returns> documentation for "M:DOL.Database.ObjectDatabase.SelectAllObjects``1"\]

#### Implements
<a href="M_DOL_Database_IObjectDatabase_SelectAllObjects__1">IObjectDatabase.SelectAllObjects(TObject)()</a><br />

## See Also


#### Reference
<a href="T_DOL_Database_ObjectDatabase">ObjectDatabase Class</a><br /><a href="Overload_DOL_Database_ObjectDatabase_SelectAllObjects">SelectAllObjects Overload</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />