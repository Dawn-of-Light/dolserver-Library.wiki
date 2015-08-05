# DamageReductionAndPowerReturnSpellHandler.OnRestoredEffectExpires Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Spells.DamageReductionAndPowerReturnSpellHandler.OnRestoredEffectExpires(DOL.GS.Effects.GameSpellEffect,System.Int32[],System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Spells">DOL.GS.Spells</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override int OnRestoredEffectExpires(
	GameSpellEffect effect,
	int[] vars,
	bool noMessages
)
```

**VB**<br />
``` VB
Public Overrides Function OnRestoredEffectExpires ( 
	effect As GameSpellEffect,
	vars As Integer(),
	noMessages As Boolean
) As Integer
```

**C++**<br />
``` C++
public:
virtual int OnRestoredEffectExpires(
	GameSpellEffect^ effect, 
	array<int>^ vars, 
	bool noMessages
) override
```

**F#**<br />
``` F#
abstract OnRestoredEffectExpires : 
        effect : GameSpellEffect * 
        vars : int[] * 
        noMessages : bool -> int 
override OnRestoredEffectExpires : 
        effect : GameSpellEffect * 
        vars : int[] * 
        noMessages : bool -> int 
```


#### Parameters
&nbsp;<dl><dt>effect</dt><dd>Type: <a href="T_DOL_GS_Effects_GameSpellEffect">DOL.GS.Effects.GameSpellEffect</a><br />\[Missing <param name="effect"/> documentation for "M:DOL.GS.Spells.DamageReductionAndPowerReturnSpellHandler.OnRestoredEffectExpires(DOL.GS.Effects.GameSpellEffect,System.Int32[],System.Boolean)"\]</dd><dt>vars</dt><dd>Type: System.Int32[]<br />\[Missing <param name="vars"/> documentation for "M:DOL.GS.Spells.DamageReductionAndPowerReturnSpellHandler.OnRestoredEffectExpires(DOL.GS.Effects.GameSpellEffect,System.Int32[],System.Boolean)"\]</dd><dt>noMessages</dt><dd>Type: System.Boolean<br />\[Missing <param name="noMessages"/> documentation for "M:DOL.GS.Spells.DamageReductionAndPowerReturnSpellHandler.OnRestoredEffectExpires(DOL.GS.Effects.GameSpellEffect,System.Int32[],System.Boolean)"\]</dd></dl>

#### Return Value
Type: Int32<br />\[Missing <returns> documentation for "M:DOL.GS.Spells.DamageReductionAndPowerReturnSpellHandler.OnRestoredEffectExpires(DOL.GS.Effects.GameSpellEffect,System.Int32[],System.Boolean)"\]

#### Implements
<a href="M_DOL_GS_Spells_ISpellHandler_OnRestoredEffectExpires">ISpellHandler.OnRestoredEffectExpires(GameSpellEffect, Int32[], Boolean)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_Spells_DamageReductionAndPowerReturnSpellHandler">DamageReductionAndPowerReturnSpellHandler Class</a><br /><a href="N_DOL_GS_Spells">DOL.GS.Spells Namespace</a><br />