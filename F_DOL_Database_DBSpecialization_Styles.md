# DBSpecialization.Styles Field
 

\[Missing <summary> documentation for "F:DOL.Database.DBSpecialization.Styles"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "KeyName", RemoteField = "SpecKeyName", 
	AutoLoad = true, AutoDelete = true)]
public DBStyle[] Styles
```

**VB**<br />
``` VB
<Relation(LocalField := "KeyName", RemoteField := "SpecKeyName", 
	AutoLoad := true, AutoDelete := true)>
Public Styles As DBStyle()
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"KeyName", RemoteField = L"SpecKeyName", 
	AutoLoad = true, AutoDelete = true)]
array<DBStyle^>^ Styles
```

**F#**<br />
``` F#
[<Relation(LocalField = "KeyName", RemoteField = "SpecKeyName", 
	AutoLoad = true, AutoDelete = true)>]
val mutable Styles: DBStyle[]
```


#### Field Value
Type: <a href="T_DOL_Database_DBStyle">DBStyle</a>[]

## See Also


#### Reference
<a href="T_DOL_Database_DBSpecialization">DBSpecialization Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />