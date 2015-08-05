# DBStyle.AttachedProcs Field
 

\[Missing <summary> documentation for "F:DOL.Database.DBStyle.AttachedProcs"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "ID", RemoteField = "StyleID", AutoLoad = true, 
	AutoDelete = false)]
public DBStyleXSpell[] AttachedProcs
```

**VB**<br />
``` VB
<Relation(LocalField := "ID", RemoteField := "StyleID", AutoLoad := true, 
	AutoDelete := false)>
Public AttachedProcs As DBStyleXSpell()
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"ID", RemoteField = L"StyleID", AutoLoad = true, 
	AutoDelete = false)]
array<DBStyleXSpell^>^ AttachedProcs
```

**F#**<br />
``` F#
[<Relation(LocalField = "ID", RemoteField = "StyleID", AutoLoad = true, 
	AutoDelete = false)>]
val mutable AttachedProcs: DBStyleXSpell[]
```


#### Field Value
Type: <a href="T_DOL_Database_DBStyleXSpell">DBStyleXSpell</a>[]

## See Also


#### Reference
<a href="T_DOL_Database_DBStyle">DBStyle Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />