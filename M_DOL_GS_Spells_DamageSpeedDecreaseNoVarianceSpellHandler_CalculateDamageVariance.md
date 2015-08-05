# DamageSpeedDecreaseNoVarianceSpellHandler.CalculateDamageVariance Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Spells.DamageSpeedDecreaseNoVarianceSpellHandler.CalculateDamageVariance(DOL.GS.GameLiving,System.Double@,System.Double@)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Spells">DOL.GS.Spells</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override void CalculateDamageVariance(
	GameLiving target,
	out double min,
	out double max
)
```

**VB**<br />
``` VB
Public Overrides Sub CalculateDamageVariance ( 
	target As GameLiving,
	<OutAttribute> ByRef min As Double,
	<OutAttribute> ByRef max As Double
)
```

**C++**<br />
``` C++
public:
virtual void CalculateDamageVariance(
	GameLiving^ target, 
	[OutAttribute] double% min, 
	[OutAttribute] double% max
) override
```

**F#**<br />
``` F#
abstract CalculateDamageVariance : 
        target : GameLiving * 
        min : float byref * 
        max : float byref -> unit 
override CalculateDamageVariance : 
        target : GameLiving * 
        min : float byref * 
        max : float byref -> unit 
```


#### Parameters
&nbsp;<dl><dt>target</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="target"/> documentation for "M:DOL.GS.Spells.DamageSpeedDecreaseNoVarianceSpellHandler.CalculateDamageVariance(DOL.GS.GameLiving,System.Double@,System.Double@)"\]</dd><dt>min</dt><dd>Type: System.Double<br />\[Missing <param name="min"/> documentation for "M:DOL.GS.Spells.DamageSpeedDecreaseNoVarianceSpellHandler.CalculateDamageVariance(DOL.GS.GameLiving,System.Double@,System.Double@)"\]</dd><dt>max</dt><dd>Type: System.Double<br />\[Missing <param name="max"/> documentation for "M:DOL.GS.Spells.DamageSpeedDecreaseNoVarianceSpellHandler.CalculateDamageVariance(DOL.GS.GameLiving,System.Double@,System.Double@)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Spells_DamageSpeedDecreaseNoVarianceSpellHandler">DamageSpeedDecreaseNoVarianceSpellHandler Class</a><br /><a href="N_DOL_GS_Spells">DOL.GS.Spells Namespace</a><br />