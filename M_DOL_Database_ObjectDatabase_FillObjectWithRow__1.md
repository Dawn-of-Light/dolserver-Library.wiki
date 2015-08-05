# ObjectDatabase.FillObjectWithRow(*TObject*) Method 
 

\[Missing <summary> documentation for "M:DOL.Database.ObjectDatabase.FillObjectWithRow``1(``0@,System.Data.DataRow,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
protected void FillObjectWithRow<TObject>(
	ref TObject dataObject,
	DataRow row,
	bool reload
)
where TObject : DataObject

```

**VB**<br />
``` VB
Protected Sub FillObjectWithRow(Of TObject As DataObject) ( 
	ByRef dataObject As TObject,
	row As DataRow,
	reload As Boolean
)
```

**C++**<br />
``` C++
protected:
generic<typename TObject>
where TObject : DataObject
void FillObjectWithRow(
	TObject% dataObject, 
	DataRow^ row, 
	bool reload
)
```

**F#**<br />
``` F#
member FillObjectWithRow : 
        dataObject : 'TObject byref * 
        row : DataRow * 
        reload : bool -> unit  when 'TObject : DataObject

```


#### Parameters
&nbsp;<dl><dt>dataObject</dt><dd>Type: *TObject*<br />\[Missing <param name="dataObject"/> documentation for "M:DOL.Database.ObjectDatabase.FillObjectWithRow``1(``0@,System.Data.DataRow,System.Boolean)"\]</dd><dt>row</dt><dd>Type: System.Data.DataRow<br />\[Missing <param name="row"/> documentation for "M:DOL.Database.ObjectDatabase.FillObjectWithRow``1(``0@,System.Data.DataRow,System.Boolean)"\]</dd><dt>reload</dt><dd>Type: System.Boolean<br />\[Missing <param name="reload"/> documentation for "M:DOL.Database.ObjectDatabase.FillObjectWithRow``1(``0@,System.Data.DataRow,System.Boolean)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TObject</dt><dd>\[Missing <typeparam name="TObject"/> documentation for "M:DOL.Database.ObjectDatabase.FillObjectWithRow``1(``0@,System.Data.DataRow,System.Boolean)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_Database_ObjectDatabase">ObjectDatabase Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />