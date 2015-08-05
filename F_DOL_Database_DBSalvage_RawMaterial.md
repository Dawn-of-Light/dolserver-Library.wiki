# DBSalvage.RawMaterial Field
 

\[Missing <summary> documentation for "F:DOL.Database.DBSalvage.RawMaterial"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "Id_nb", RemoteField = "Id_nb", AutoLoad = true, 
	AutoDelete = false)]
public ItemTemplate RawMaterial
```

**VB**<br />
``` VB
<Relation(LocalField := "Id_nb", RemoteField := "Id_nb", AutoLoad := true, 
	AutoDelete := false)>
Public RawMaterial As ItemTemplate
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"Id_nb", RemoteField = L"Id_nb", AutoLoad = true, 
	AutoDelete = false)]
ItemTemplate^ RawMaterial
```

**F#**<br />
``` F#
[<Relation(LocalField = "Id_nb", RemoteField = "Id_nb", AutoLoad = true, 
	AutoDelete = false)>]
val mutable RawMaterial: ItemTemplate
```


#### Field Value
Type: <a href="T_DOL_Database_ItemTemplate">ItemTemplate</a>

## See Also


#### Reference
<a href="T_DOL_Database_DBSalvage">DBSalvage Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />