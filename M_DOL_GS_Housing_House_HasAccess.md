# House.HasAccess Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Housing.House.HasAccess(DOL.GS.GamePlayer,System.Func{DOL.Database.DBHousePermissions,System.Boolean})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Housing">DOL.GS.Housing</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private bool HasAccess(
	GamePlayer player,
	Func<DBHousePermissions, bool> accessExpression
)
```

**VB**<br />
``` VB
Private Function HasAccess ( 
	player As GamePlayer,
	accessExpression As Func(Of DBHousePermissions, Boolean)
) As Boolean
```

**C++**<br />
``` C++
private:
bool HasAccess(
	GamePlayer^ player, 
	Func<DBHousePermissions^, bool>^ accessExpression
)
```

**F#**<br />
``` F#
private member HasAccess : 
        player : GamePlayer * 
        accessExpression : Func<DBHousePermissions, bool> -> bool 

```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.Housing.House.HasAccess(DOL.GS.GamePlayer,System.Func{DOL.Database.DBHousePermissions,System.Boolean})"\]</dd><dt>accessExpression</dt><dd>Type: System.Func(<a href="T_DOL_Database_DBHousePermissions">DBHousePermissions</a>, Boolean)<br />\[Missing <param name="accessExpression"/> documentation for "M:DOL.GS.Housing.House.HasAccess(DOL.GS.GamePlayer,System.Func{DOL.Database.DBHousePermissions,System.Boolean})"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.Housing.House.HasAccess(DOL.GS.GamePlayer,System.Func{DOL.Database.DBHousePermissions,System.Boolean})"\]

## See Also


#### Reference
<a href="T_DOL_GS_Housing_House">House Class</a><br /><a href="N_DOL_GS_Housing">DOL.GS.Housing Namespace</a><br />