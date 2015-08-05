# AbstractServerRules.IsAllowedToCastSpell Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToCastSpell(DOL.GS.GameLiving,DOL.GS.GameLiving,DOL.GS.Spell,DOL.GS.SpellLine)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool IsAllowedToCastSpell(
	GameLiving caster,
	GameLiving target,
	Spell spell,
	SpellLine spellLine
)
```

**VB**<br />
``` VB
Public Overridable Function IsAllowedToCastSpell ( 
	caster As GameLiving,
	target As GameLiving,
	spell As Spell,
	spellLine As SpellLine
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsAllowedToCastSpell(
	GameLiving^ caster, 
	GameLiving^ target, 
	Spell^ spell, 
	SpellLine^ spellLine
)
```

**F#**<br />
``` F#
abstract IsAllowedToCastSpell : 
        caster : GameLiving * 
        target : GameLiving * 
        spell : Spell * 
        spellLine : SpellLine -> bool 
override IsAllowedToCastSpell : 
        caster : GameLiving * 
        target : GameLiving * 
        spell : Spell * 
        spellLine : SpellLine -> bool 
```


#### Parameters
&nbsp;<dl><dt>caster</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="caster"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToCastSpell(DOL.GS.GameLiving,DOL.GS.GameLiving,DOL.GS.Spell,DOL.GS.SpellLine)"\]</dd><dt>target</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="target"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToCastSpell(DOL.GS.GameLiving,DOL.GS.GameLiving,DOL.GS.Spell,DOL.GS.SpellLine)"\]</dd><dt>spell</dt><dd>Type: <a href="T_DOL_GS_Spell">DOL.GS.Spell</a><br />\[Missing <param name="spell"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToCastSpell(DOL.GS.GameLiving,DOL.GS.GameLiving,DOL.GS.Spell,DOL.GS.SpellLine)"\]</dd><dt>spellLine</dt><dd>Type: <a href="T_DOL_GS_SpellLine">DOL.GS.SpellLine</a><br />\[Missing <param name="spellLine"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToCastSpell(DOL.GS.GameLiving,DOL.GS.GameLiving,DOL.GS.Spell,DOL.GS.SpellLine)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToCastSpell(DOL.GS.GameLiving,DOL.GS.GameLiving,DOL.GS.Spell,DOL.GS.SpellLine)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_IsAllowedToCastSpell">IServerRules.IsAllowedToCastSpell(GameLiving, GameLiving, Spell, SpellLine)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />