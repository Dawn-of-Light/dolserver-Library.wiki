# Zone.GetNPCsOfZone Method (eRealm[], Int32, Int32, Int32, Int32, Boolean)
 

\[Missing <summary> documentation for "M:DOL.GS.Zone.GetNPCsOfZone(DOL.GS.eRealm[],System.Int32,System.Int32,System.Int32,System.Int32,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public List<GameNPC> GetNPCsOfZone(
	eRealm[] realms,
	int minLevel,
	int maxLevel,
	int compareLevel,
	int conLevel,
	bool firstOnly
)
```

**VB**<br />
``` VB
Public Function GetNPCsOfZone ( 
	realms As eRealm(),
	minLevel As Integer,
	maxLevel As Integer,
	compareLevel As Integer,
	conLevel As Integer,
	firstOnly As Boolean
) As List(Of GameNPC)
```

**C++**<br />
``` C++
public:
List<GameNPC^>^ GetNPCsOfZone(
	array<eRealm>^ realms, 
	int minLevel, 
	int maxLevel, 
	int compareLevel, 
	int conLevel, 
	bool firstOnly
)
```

**F#**<br />
``` F#
member GetNPCsOfZone : 
        realms : eRealm[] * 
        minLevel : int * 
        maxLevel : int * 
        compareLevel : int * 
        conLevel : int * 
        firstOnly : bool -> List<GameNPC> 

```


#### Parameters
&nbsp;<dl><dt>realms</dt><dd>Type: <a href="T_DOL_GS_eRealm">DOL.GS.eRealm</a>[]<br />\[Missing <param name="realms"/> documentation for "M:DOL.GS.Zone.GetNPCsOfZone(DOL.GS.eRealm[],System.Int32,System.Int32,System.Int32,System.Int32,System.Boolean)"\]</dd><dt>minLevel</dt><dd>Type: System.Int32<br />\[Missing <param name="minLevel"/> documentation for "M:DOL.GS.Zone.GetNPCsOfZone(DOL.GS.eRealm[],System.Int32,System.Int32,System.Int32,System.Int32,System.Boolean)"\]</dd><dt>maxLevel</dt><dd>Type: System.Int32<br />\[Missing <param name="maxLevel"/> documentation for "M:DOL.GS.Zone.GetNPCsOfZone(DOL.GS.eRealm[],System.Int32,System.Int32,System.Int32,System.Int32,System.Boolean)"\]</dd><dt>compareLevel</dt><dd>Type: System.Int32<br />\[Missing <param name="compareLevel"/> documentation for "M:DOL.GS.Zone.GetNPCsOfZone(DOL.GS.eRealm[],System.Int32,System.Int32,System.Int32,System.Int32,System.Boolean)"\]</dd><dt>conLevel</dt><dd>Type: System.Int32<br />\[Missing <param name="conLevel"/> documentation for "M:DOL.GS.Zone.GetNPCsOfZone(DOL.GS.eRealm[],System.Int32,System.Int32,System.Int32,System.Int32,System.Boolean)"\]</dd><dt>firstOnly</dt><dd>Type: System.Boolean<br />\[Missing <param name="firstOnly"/> documentation for "M:DOL.GS.Zone.GetNPCsOfZone(DOL.GS.eRealm[],System.Int32,System.Int32,System.Int32,System.Int32,System.Boolean)"\]</dd></dl>

#### Return Value
Type: List(<a href="T_DOL_GS_GameNPC">GameNPC</a>)<br />\[Missing <returns> documentation for "M:DOL.GS.Zone.GetNPCsOfZone(DOL.GS.eRealm[],System.Int32,System.Int32,System.Int32,System.Int32,System.Boolean)"\]

## See Also


#### Reference
<a href="T_DOL_GS_Zone">Zone Class</a><br /><a href="Overload_DOL_GS_Zone_GetNPCsOfZone">GetNPCsOfZone Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />