# CharacterCreateRequestHandler.IsCustomPointsDistributionValid Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.Client.v168.CharacterCreateRequestHandler.IsCustomPointsDistributionValid(DOL.Database.DOLCharacters,System.Collections.Generic.IDictionary{DOL.GS.eStat,System.Int32},System.Int32@)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static bool IsCustomPointsDistributionValid(
	DOLCharacters character,
	IDictionary<eStat, int> stats,
	out int points
)
```

**VB**<br />
``` VB
Public Shared Function IsCustomPointsDistributionValid ( 
	character As DOLCharacters,
	stats As IDictionary(Of eStat, Integer),
	<OutAttribute> ByRef points As Integer
) As Boolean
```

**C++**<br />
``` C++
public:
static bool IsCustomPointsDistributionValid(
	DOLCharacters^ character, 
	IDictionary<eStat, int>^ stats, 
	[OutAttribute] int% points
)
```

**F#**<br />
``` F#
static member IsCustomPointsDistributionValid : 
        character : DOLCharacters * 
        stats : IDictionary<eStat, int> * 
        points : int byref -> bool 

```


#### Parameters
&nbsp;<dl><dt>character</dt><dd>Type: <a href="T_DOL_Database_DOLCharacters">DOL.Database.DOLCharacters</a><br />\[Missing <param name="character"/> documentation for "M:DOL.GS.PacketHandler.Client.v168.CharacterCreateRequestHandler.IsCustomPointsDistributionValid(DOL.Database.DOLCharacters,System.Collections.Generic.IDictionary{DOL.GS.eStat,System.Int32},System.Int32@)"\]</dd><dt>stats</dt><dd>Type: System.Collections.Generic.IDictionary(<a href="T_DOL_GS_eStat">eStat</a>, Int32)<br />\[Missing <param name="stats"/> documentation for "M:DOL.GS.PacketHandler.Client.v168.CharacterCreateRequestHandler.IsCustomPointsDistributionValid(DOL.Database.DOLCharacters,System.Collections.Generic.IDictionary{DOL.GS.eStat,System.Int32},System.Int32@)"\]</dd><dt>points</dt><dd>Type: System.Int32<br />\[Missing <param name="points"/> documentation for "M:DOL.GS.PacketHandler.Client.v168.CharacterCreateRequestHandler.IsCustomPointsDistributionValid(DOL.Database.DOLCharacters,System.Collections.Generic.IDictionary{DOL.GS.eStat,System.Int32},System.Int32@)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.PacketHandler.Client.v168.CharacterCreateRequestHandler.IsCustomPointsDistributionValid(DOL.Database.DOLCharacters,System.Collections.Generic.IDictionary{DOL.GS.eStat,System.Int32},System.Int32@)"\]

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_Client_v168_CharacterCreateRequestHandler">CharacterCreateRequestHandler Class</a><br /><a href="N_DOL_GS_PacketHandler_Client_v168">DOL.GS.PacketHandler.Client.v168 Namespace</a><br />