# InventoryItem.IUWrapper Property 
 

\[Missing <summary> documentation for "P:DOL.Database.InventoryItem.IUWrapper"\]

**Namespace:**&nbsp;<a href="N_DOL_Database">DOL.Database</a><br />**Assembly:**&nbsp;DOLDatabase (in DOLDatabase.dll) Version: 1.9.7.18691

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "UTemplate_Id", RemoteField = "Id_nb", 
	AutoLoad = true, AutoDelete = true)]
public ItemUnique IUWrapper { get; set; }
```

**VB**<br />
``` VB
<Relation(LocalField := "UTemplate_Id", RemoteField := "Id_nb", 
	AutoLoad := true, AutoDelete := true)>
Public Property IUWrapper As ItemUnique
	Get
	Set
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"UTemplate_Id", RemoteField = L"Id_nb", 
	AutoLoad = true, AutoDelete = true)]
property ItemUnique^ IUWrapper {
	ItemUnique^ get ();
	void set (ItemUnique^ value);
}
```

**F#**<br />
``` F#
[<Relation(LocalField = "UTemplate_Id", RemoteField = "Id_nb", 
	AutoLoad = true, AutoDelete = true)>]
member IUWrapper : ItemUnique with get, set

```


#### Property Value
Type: <a href="T_DOL_Database_ItemUnique">ItemUnique</a>

## See Also


#### Reference
<a href="T_DOL_Database_InventoryItem">InventoryItem Class</a><br /><a href="N_DOL_Database">DOL.Database Namespace</a><br />