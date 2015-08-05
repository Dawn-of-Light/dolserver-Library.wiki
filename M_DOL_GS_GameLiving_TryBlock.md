# GameLiving.TryBlock Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameLiving.TryBlock(DOL.GS.AttackData,DOL.GS.AttackData,System.Double,System.Int32,DOL.GS.Effects.EngageEffect)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
protected virtual double TryBlock(
	AttackData ad,
	AttackData lastAD,
	double attackerConLevel,
	int attackerCount,
	EngageEffect engage
)
```

**VB**<br />
``` VB
Protected Overridable Function TryBlock ( 
	ad As AttackData,
	lastAD As AttackData,
	attackerConLevel As Double,
	attackerCount As Integer,
	engage As EngageEffect
) As Double
```

**C++**<br />
``` C++
protected:
virtual double TryBlock(
	AttackData^ ad, 
	AttackData^ lastAD, 
	double attackerConLevel, 
	int attackerCount, 
	EngageEffect^ engage
)
```

**F#**<br />
``` F#
abstract TryBlock : 
        ad : AttackData * 
        lastAD : AttackData * 
        attackerConLevel : float * 
        attackerCount : int * 
        engage : EngageEffect -> float 
override TryBlock : 
        ad : AttackData * 
        lastAD : AttackData * 
        attackerConLevel : float * 
        attackerCount : int * 
        engage : EngageEffect -> float 
```


#### Parameters
&nbsp;<dl><dt>ad</dt><dd>Type: <a href="T_DOL_GS_AttackData">DOL.GS.AttackData</a><br />\[Missing <param name="ad"/> documentation for "M:DOL.GS.GameLiving.TryBlock(DOL.GS.AttackData,DOL.GS.AttackData,System.Double,System.Int32,DOL.GS.Effects.EngageEffect)"\]</dd><dt>lastAD</dt><dd>Type: <a href="T_DOL_GS_AttackData">DOL.GS.AttackData</a><br />\[Missing <param name="lastAD"/> documentation for "M:DOL.GS.GameLiving.TryBlock(DOL.GS.AttackData,DOL.GS.AttackData,System.Double,System.Int32,DOL.GS.Effects.EngageEffect)"\]</dd><dt>attackerConLevel</dt><dd>Type: System.Double<br />\[Missing <param name="attackerConLevel"/> documentation for "M:DOL.GS.GameLiving.TryBlock(DOL.GS.AttackData,DOL.GS.AttackData,System.Double,System.Int32,DOL.GS.Effects.EngageEffect)"\]</dd><dt>attackerCount</dt><dd>Type: System.Int32<br />\[Missing <param name="attackerCount"/> documentation for "M:DOL.GS.GameLiving.TryBlock(DOL.GS.AttackData,DOL.GS.AttackData,System.Double,System.Int32,DOL.GS.Effects.EngageEffect)"\]</dd><dt>engage</dt><dd>Type: <a href="T_DOL_GS_Effects_EngageEffect">DOL.GS.Effects.EngageEffect</a><br />\[Missing <param name="engage"/> documentation for "M:DOL.GS.GameLiving.TryBlock(DOL.GS.AttackData,DOL.GS.AttackData,System.Double,System.Int32,DOL.GS.Effects.EngageEffect)"\]</dd></dl>

#### Return Value
Type: Double<br />\[Missing <returns> documentation for "M:DOL.GS.GameLiving.TryBlock(DOL.GS.AttackData,DOL.GS.AttackData,System.Double,System.Int32,DOL.GS.Effects.EngageEffect)"\]

## See Also


#### Reference
<a href="T_DOL_GS_GameLiving">GameLiving Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />