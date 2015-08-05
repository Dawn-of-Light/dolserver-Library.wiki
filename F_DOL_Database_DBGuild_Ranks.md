# DBGuild.Ranks Field
 

\[Missing <summary> documentation for "F:DOL.Database.DBGuild.Ranks"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "GuildID", RemoteField = "GuildID", 
	AutoLoad = true, AutoDelete = true)]
public DBRank[] Ranks
```

**VB**<br />
``` VB
<Relation(LocalField := "GuildID", RemoteField := "GuildID", 
	AutoLoad := true, AutoDelete := true)>
Public Ranks As DBRank()
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"GuildID", RemoteField = L"GuildID", 
	AutoLoad = true, AutoDelete = true)]
array<DBRank^>^ Ranks
```

**F#**<br />
``` F#
[<Relation(LocalField = "GuildID", RemoteField = "GuildID", 
	AutoLoad = true, AutoDelete = true)>]
val mutable Ranks: DBRank[]
```


#### Field Value
Type: <a href="T_DOL_Database_DBRank">DBRank</a>[]

## See Also


#### Reference
<a href="T_DOL_Database_DBGuild">DBGuild Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />