# DBSpell.CustomValues Field
 

\[Missing <summary> documentation for "F:DOL.Database.DBSpell.CustomValues"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "SpellID", RemoteField = "SpellID", 
	AutoLoad = true, AutoDelete = true)]
public DBSpellXCustomValues[] CustomValues
```

**VB**<br />
``` VB
<Relation(LocalField := "SpellID", RemoteField := "SpellID", 
	AutoLoad := true, AutoDelete := true)>
Public CustomValues As DBSpellXCustomValues()
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"SpellID", RemoteField = L"SpellID", 
	AutoLoad = true, AutoDelete = true)]
array<DBSpellXCustomValues^>^ CustomValues
```

**F#**<br />
``` F#
[<Relation(LocalField = "SpellID", RemoteField = "SpellID", 
	AutoLoad = true, AutoDelete = true)>]
val mutable CustomValues: DBSpellXCustomValues[]
```


#### Field Value
Type: <a href="T_DOL_Database_DBSpellXCustomValues">DBSpellXCustomValues</a>[]

## See Also


#### Reference
<a href="T_DOL_Database_DBSpell">DBSpell Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />