# StarterEquipment.Template Field
 

\[Missing <summary> documentation for "F:DOL.GS.GameEvents.StarterEquipment.Template"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_GameEvents">DOL.GS.GameEvents</a><br />**Assembly:**&nbsp;GameServerScripts (in GameServerScripts.dll) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
[Relation(LocalField = "TemplateID", RemoteField = "Id_nb", 
	AutoLoad = true, AutoDelete = false)]
public ItemTemplate Template
```

**VB**<br />
``` VB
<Relation(LocalField := "TemplateID", RemoteField := "Id_nb", 
	AutoLoad := true, AutoDelete := false)>
Public Template As ItemTemplate
```

**C++**<br />
``` C++
public:
[Relation(LocalField = L"TemplateID", RemoteField = L"Id_nb", 
	AutoLoad = true, AutoDelete = false)]
ItemTemplate^ Template
```

**F#**<br />
``` F#
[<Relation(LocalField = "TemplateID", RemoteField = "Id_nb", 
	AutoLoad = true, AutoDelete = false)>]
val mutable Template: ItemTemplate
```


#### Field Value
Type: <a href="T_DOL_Database_ItemTemplate">ItemTemplate</a>

## See Also


#### Reference
<a href="T_DOL_GS_GameEvents_StarterEquipment">StarterEquipment Class</a><br /><a href="N_DOL_GS_GameEvents">DOL.GS.GameEvents Namespace</a><br />