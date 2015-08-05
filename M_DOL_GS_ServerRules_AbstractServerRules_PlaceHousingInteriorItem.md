# AbstractServerRules.PlaceHousingInteriorItem Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.PlaceHousingInteriorItem(DOL.GS.Housing.House,DOL.Database.ItemTemplate,DOL.GS.IPoint3D,System.UInt16)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual GameStaticItem PlaceHousingInteriorItem(
	House house,
	ItemTemplate item,
	IPoint3D location,
	ushort heading
)
```

**VB**<br />
``` VB
Public Overridable Function PlaceHousingInteriorItem ( 
	house As House,
	item As ItemTemplate,
	location As IPoint3D,
	heading As UShort
) As GameStaticItem
```

**C++**<br />
``` C++
public:
virtual GameStaticItem^ PlaceHousingInteriorItem(
	House^ house, 
	ItemTemplate^ item, 
	IPoint3D^ location, 
	unsigned short heading
)
```

**F#**<br />
``` F#
abstract PlaceHousingInteriorItem : 
        house : House * 
        item : ItemTemplate * 
        location : IPoint3D * 
        heading : uint16 -> GameStaticItem 
override PlaceHousingInteriorItem : 
        house : House * 
        item : ItemTemplate * 
        location : IPoint3D * 
        heading : uint16 -> GameStaticItem 
```


#### Parameters
&nbsp;<dl><dt>house</dt><dd>Type: <a href="T_DOL_GS_Housing_House">DOL.GS.Housing.House</a><br />\[Missing <param name="house"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.PlaceHousingInteriorItem(DOL.GS.Housing.House,DOL.Database.ItemTemplate,DOL.GS.IPoint3D,System.UInt16)"\]</dd><dt>item</dt><dd>Type: <a href="T_DOL_Database_ItemTemplate">DOL.Database.ItemTemplate</a><br />\[Missing <param name="item"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.PlaceHousingInteriorItem(DOL.GS.Housing.House,DOL.Database.ItemTemplate,DOL.GS.IPoint3D,System.UInt16)"\]</dd><dt>location</dt><dd>Type: <a href="T_DOL_GS_IPoint3D">DOL.GS.IPoint3D</a><br />\[Missing <param name="location"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.PlaceHousingInteriorItem(DOL.GS.Housing.House,DOL.Database.ItemTemplate,DOL.GS.IPoint3D,System.UInt16)"\]</dd><dt>heading</dt><dd>Type: System.UInt16<br />\[Missing <param name="heading"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.PlaceHousingInteriorItem(DOL.GS.Housing.House,DOL.Database.ItemTemplate,DOL.GS.IPoint3D,System.UInt16)"\]</dd></dl>

#### Return Value
Type: <a href="T_DOL_GS_GameStaticItem">GameStaticItem</a><br />\[Missing <returns> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.PlaceHousingInteriorItem(DOL.GS.Housing.House,DOL.Database.ItemTemplate,DOL.GS.IPoint3D,System.UInt16)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_PlaceHousingInteriorItem">IServerRules.PlaceHousingInteriorItem(House, ItemTemplate, IPoint3D, UInt16)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />