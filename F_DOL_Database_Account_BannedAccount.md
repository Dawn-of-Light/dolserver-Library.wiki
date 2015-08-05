# Account.BannedAccount Field
 

\[Missing <summary> documentation for "F:DOL.Database.Account.BannedAccount"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "Name", RemoteField = "Account", AutoLoad = true, 
	AutoDelete = true)]
public DBBannedAccount[] BannedAccount
```

**VB**<br />
``` VB
<Relation(LocalField := "Name", RemoteField := "Account", AutoLoad := true, 
	AutoDelete := true)>
Public BannedAccount As DBBannedAccount()
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"Name", RemoteField = L"Account", AutoLoad = true, 
	AutoDelete = true)]
array<DBBannedAccount^>^ BannedAccount
```

**F#**<br />
``` F#
[<Relation(LocalField = "Name", RemoteField = "Account", AutoLoad = true, 
	AutoDelete = true)>]
val mutable BannedAccount: DBBannedAccount[]
```


#### Field Value
Type: <a href="T_DOL_Database_DBBannedAccount">DBBannedAccount</a>[]

## See Also


#### Reference
<a href="T_DOL_Database_Account">Account Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />