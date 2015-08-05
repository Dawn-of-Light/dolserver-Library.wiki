# GamePlayer.GetAllUsableSkills Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GamePlayer.GetAllUsableSkills(System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual List<Tuple<Skill, Skill>> GetAllUsableSkills(
	bool update = false
)
```

**VB**<br />
``` VB
Public Overridable Function GetAllUsableSkills ( 
	Optional update As Boolean = false
) As List(Of Tuple(Of Skill, Skill))
```

**C++**<br />
``` C++
public:
virtual List<Tuple<Skill^, Skill^>^>^ GetAllUsableSkills(
	bool update = false
)
```

**F#**<br />
``` F#
abstract GetAllUsableSkills : 
        ?update : bool 
(* Defaults:
        let _update = defaultArg update false
*)
-> List<Tuple<Skill, Skill>> 
override GetAllUsableSkills : 
        ?update : bool 
(* Defaults:
        let _update = defaultArg update false
*)
-> List<Tuple<Skill, Skill>> 
```


#### Parameters
&nbsp;<dl><dt>update (Optional)</dt><dd>Type: System.Boolean<br />\[Missing <param name="update"/> documentation for "M:DOL.GS.GamePlayer.GetAllUsableSkills(System.Boolean)"\]</dd></dl>

#### Return Value
Type: List(Tuple(<a href="T_DOL_GS_Skill">Skill</a>, <a href="T_DOL_GS_Skill">Skill</a>))<br />\[Missing <returns> documentation for "M:DOL.GS.GamePlayer.GetAllUsableSkills(System.Boolean)"\]

## See Also


#### Reference
<a href="T_DOL_GS_GamePlayer">GamePlayer Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />