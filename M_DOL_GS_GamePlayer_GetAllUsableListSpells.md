# GamePlayer.GetAllUsableListSpells Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GamePlayer.GetAllUsableListSpells(System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual List<Tuple<SpellLine, List<Skill>>> GetAllUsableListSpells(
	bool update = false
)
```

**VB**<br />
``` VB
Public Overridable Function GetAllUsableListSpells ( 
	Optional update As Boolean = false
) As List(Of Tuple(Of SpellLine, List(Of Skill)))
```

**C++**<br />
``` C++
public:
virtual List<Tuple<SpellLine^, List<Skill^>^>^>^ GetAllUsableListSpells(
	bool update = false
)
```

**F#**<br />
``` F#
abstract GetAllUsableListSpells : 
        ?update : bool 
(* Defaults:
        let _update = defaultArg update false
*)
-> List<Tuple<SpellLine, List<Skill>>> 
override GetAllUsableListSpells : 
        ?update : bool 
(* Defaults:
        let _update = defaultArg update false
*)
-> List<Tuple<SpellLine, List<Skill>>> 
```


#### Parameters
&nbsp;<dl><dt>update (Optional)</dt><dd>Type: System.Boolean<br />\[Missing <param name="update"/> documentation for "M:DOL.GS.GamePlayer.GetAllUsableListSpells(System.Boolean)"\]</dd></dl>

#### Return Value
Type: List(Tuple(<a href="T_DOL_GS_SpellLine">SpellLine</a>, List(<a href="T_DOL_GS_Skill">Skill</a>)))<br />\[Missing <returns> documentation for "M:DOL.GS.GamePlayer.GetAllUsableListSpells(System.Boolean)"\]

## See Also


#### Reference
<a href="T_DOL_GS_GamePlayer">GamePlayer Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />