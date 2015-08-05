# Account.Characters Field
 

\[Missing <summary> documentation for "F:DOL.Database.Account.Characters"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "Name", RemoteField = "AccountName", 
	AutoLoad = true, AutoDelete = true)]
public DOLCharacters[] Characters
```

**VB**<br />
``` VB
<Relation(LocalField := "Name", RemoteField := "AccountName", 
	AutoLoad := true, AutoDelete := true)>
Public Characters As DOLCharacters()
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"Name", RemoteField = L"AccountName", 
	AutoLoad = true, AutoDelete = true)]
array<DOLCharacters^>^ Characters
```

**F#**<br />
``` F#
[<Relation(LocalField = "Name", RemoteField = "AccountName", 
	AutoLoad = true, AutoDelete = true)>]
val mutable Characters: DOLCharacters[]
```


#### Field Value
Type: <a href="T_DOL_Database_DOLCharacters">DOLCharacters</a>[]

## See Also


#### Reference
<a href="T_DOL_Database_Account">Account Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />