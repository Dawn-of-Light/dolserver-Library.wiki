# DBSpecialization.AbilityConstraints Field
 

\[Missing <summary> documentation for "F:DOL.Database.DBSpecialization.AbilityConstraints"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "KeyName", RemoteField = "Spec", AutoLoad = true, 
	AutoDelete = true)]
public DBSpecXAbility[] AbilityConstraints
```

**VB**<br />
``` VB
<Relation(LocalField := "KeyName", RemoteField := "Spec", AutoLoad := true, 
	AutoDelete := true)>
Public AbilityConstraints As DBSpecXAbility()
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"KeyName", RemoteField = L"Spec", AutoLoad = true, 
	AutoDelete = true)]
array<DBSpecXAbility^>^ AbilityConstraints
```

**F#**<br />
``` F#
[<Relation(LocalField = "KeyName", RemoteField = "Spec", AutoLoad = true, 
	AutoDelete = true)>]
val mutable AbilityConstraints: DBSpecXAbility[]
```


#### Field Value
Type: <a href="T_DOL_Database_DBSpecXAbility">DBSpecXAbility</a>[]

## See Also


#### Reference
<a href="T_DOL_Database_DBSpecialization">DBSpecialization Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />