# DBSpecialization.SpellLines Field
 

\[Missing <summary> documentation for "F:DOL.Database.DBSpecialization.SpellLines"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "KeyName", RemoteField = "Spec", AutoLoad = true, 
	AutoDelete = false)]
public DBSpellLine[] SpellLines
```

**VB**<br />
``` VB
<Relation(LocalField := "KeyName", RemoteField := "Spec", AutoLoad := true, 
	AutoDelete := false)>
Public SpellLines As DBSpellLine()
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"KeyName", RemoteField = L"Spec", AutoLoad = true, 
	AutoDelete = false)]
array<DBSpellLine^>^ SpellLines
```

**F#**<br />
``` F#
[<Relation(LocalField = "KeyName", RemoteField = "Spec", AutoLoad = true, 
	AutoDelete = false)>]
val mutable SpellLines: DBSpellLine[]
```


#### Field Value
Type: <a href="T_DOL_Database_DBSpellLine">DBSpellLine</a>[]

## See Also


#### Reference
<a href="T_DOL_Database_DBSpecialization">DBSpecialization Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />