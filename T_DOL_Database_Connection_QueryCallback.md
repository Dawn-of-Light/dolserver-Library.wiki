# QueryCallback Delegate
 

\[Missing <summary> documentation for "T:DOL.Database.Connection.QueryCallback"\]

**Namespace:**&nbsp;<a href="N_DOL_Database_Connection">DOL.Database.Connection</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
public delegate void QueryCallback(
	IDataReader reader
)
```

**VB**<br />
``` VB
Public Delegate Sub QueryCallback ( 
	reader As IDataReader
)
```

**C++**<br />
``` C++
public delegate void QueryCallback(
	IDataReader^ reader
)
```

**F#**<br />
``` F#
type QueryCallback = 
    delegate of 
        reader : IDataReader -> unit
```


#### Parameters
&nbsp;<dl><dt>reader</dt><dd>Type: System.Data.IDataReader<br /></dd></dl>

## See Also


#### Reference
<a href="N_DOL_Database_Connection">DOL.Database.Connection Namespace</a><br />