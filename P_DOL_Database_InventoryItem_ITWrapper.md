# InventoryItem.ITWrapper Property 
 

\[Missing <summary> documentation for "P:DOL.Database.InventoryItem.ITWrapper"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "ITemplate_Id", RemoteField = "Id_nb", 
	AutoLoad = true, AutoDelete = false)]
public ItemTemplate ITWrapper { get; set; }
```

**VB**<br />
``` VB
<Relation(LocalField := "ITemplate_Id", RemoteField := "Id_nb", 
	AutoLoad := true, AutoDelete := false)>
Public Property ITWrapper As ItemTemplate
	Get
	Set
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"ITemplate_Id", RemoteField = L"Id_nb", 
	AutoLoad = true, AutoDelete = false)]
property ItemTemplate^ ITWrapper {
	ItemTemplate^ get ();
	void set (ItemTemplate^ value);
}
```

**F#**<br />
``` F#
[<Relation(LocalField = "ITemplate_Id", RemoteField = "Id_nb", 
	AutoLoad = true, AutoDelete = false)>]
member ITWrapper : ItemTemplate with get, set

```


#### Property Value
Type: <a href="T_DOL_Database_ItemTemplate">ItemTemplate</a>

## See Also


#### Reference
<a href="T_DOL_Database_InventoryItem">InventoryItem Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />