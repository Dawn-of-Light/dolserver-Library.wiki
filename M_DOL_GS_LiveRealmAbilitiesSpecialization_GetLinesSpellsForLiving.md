# LiveRealmAbilitiesSpecialization.GetLinesSpellsForLiving Method (GameLiving, Int32)
 

\[Missing <summary> documentation for "M:DOL.GS.LiveRealmAbilitiesSpecialization.GetLinesSpellsForLiving(DOL.GS.GameLiving,System.Int32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
protected override IDictionary<SpellLine, List<Skill>> GetLinesSpellsForLiving(
	GameLiving living,
	int level
)
```

**VB**<br />
``` VB
Protected Overrides Function GetLinesSpellsForLiving ( 
	living As GameLiving,
	level As Integer
) As IDictionary(Of SpellLine, List(Of Skill))
```

**C++**<br />
``` C++
protected:
virtual IDictionary<SpellLine^, List<Skill^>^>^ GetLinesSpellsForLiving(
	GameLiving^ living, 
	int level
) override
```

**F#**<br />
``` F#
abstract GetLinesSpellsForLiving : 
        living : GameLiving * 
        level : int -> IDictionary<SpellLine, List<Skill>> 
override GetLinesSpellsForLiving : 
        living : GameLiving * 
        level : int -> IDictionary<SpellLine, List<Skill>> 
```


#### Parameters
&nbsp;<dl><dt>living</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="living"/> documentation for "M:DOL.GS.LiveRealmAbilitiesSpecialization.GetLinesSpellsForLiving(DOL.GS.GameLiving,System.Int32)"\]</dd><dt>level</dt><dd>Type: System.Int32<br />\[Missing <param name="level"/> documentation for "M:DOL.GS.LiveRealmAbilitiesSpecialization.GetLinesSpellsForLiving(DOL.GS.GameLiving,System.Int32)"\]</dd></dl>

#### Return Value
Type: IDictionary(<a href="T_DOL_GS_SpellLine">SpellLine</a>, List(<a href="T_DOL_GS_Skill">Skill</a>))<br />\[Missing <returns> documentation for "M:DOL.GS.LiveRealmAbilitiesSpecialization.GetLinesSpellsForLiving(DOL.GS.GameLiving,System.Int32)"\]

## See Also


#### Reference
<a href="T_DOL_GS_LiveRealmAbilitiesSpecialization">LiveRealmAbilitiesSpecialization Class</a><br /><a href="Overload_DOL_GS_LiveRealmAbilitiesSpecialization_GetLinesSpellsForLiving">GetLinesSpellsForLiving Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />