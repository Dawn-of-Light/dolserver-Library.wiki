# DBAlliance.DBguilds Field
 

\[Missing <summary> documentation for "F:DOL.Database.DBAlliance.DBguilds"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "ObjectId", RemoteField = "AllianceID", 
	AutoLoad = true, AutoDelete = false)]
public DBGuild[] DBguilds
```

**VB**<br />
``` VB
<Relation(LocalField := "ObjectId", RemoteField := "AllianceID", 
	AutoLoad := true, AutoDelete := false)>
Public DBguilds As DBGuild()
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"ObjectId", RemoteField = L"AllianceID", 
	AutoLoad = true, AutoDelete = false)]
array<DBGuild^>^ DBguilds
```

**F#**<br />
``` F#
[<Relation(LocalField = "ObjectId", RemoteField = "AllianceID", 
	AutoLoad = true, AutoDelete = false)>]
val mutable DBguilds: DBGuild[]
```


#### Field Value
Type: <a href="T_DOL_Database_DBGuild">DBGuild</a>[]

## See Also


#### Reference
<a href="T_DOL_Database_DBAlliance">DBAlliance Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />