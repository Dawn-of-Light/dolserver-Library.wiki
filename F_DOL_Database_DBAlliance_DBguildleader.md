# DBAlliance.DBguildleader Field
 

\[Missing <summary> documentation for "F:DOL.Database.DBAlliance.DBguildleader"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "AllianceName", RemoteField = "GuildName", 
	AutoLoad = true, AutoDelete = false)]
public DBGuild DBguildleader
```

**VB**<br />
``` VB
<Relation(LocalField := "AllianceName", RemoteField := "GuildName", 
	AutoLoad := true, AutoDelete := false)>
Public DBguildleader As DBGuild
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"AllianceName", RemoteField = L"GuildName", 
	AutoLoad = true, AutoDelete = false)]
DBGuild^ DBguildleader
```

**F#**<br />
``` F#
[<Relation(LocalField = "AllianceName", RemoteField = "GuildName", 
	AutoLoad = true, AutoDelete = false)>]
val mutable DBguildleader: DBGuild
```


#### Field Value
Type: <a href="T_DOL_Database_DBGuild">DBGuild</a>

## See Also


#### Reference
<a href="T_DOL_Database_DBAlliance">DBAlliance Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />