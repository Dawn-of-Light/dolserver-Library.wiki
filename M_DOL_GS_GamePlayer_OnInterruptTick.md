# GamePlayer.OnInterruptTick Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GamePlayer.OnInterruptTick(DOL.GS.GameLiving,DOL.GS.AttackData.eAttackType)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
protected override bool OnInterruptTick(
	GameLiving attacker,
	AttackData.eAttackType attackType
)
```

**VB**<br />
``` VB
Protected Overrides Function OnInterruptTick ( 
	attacker As GameLiving,
	attackType As AttackData.eAttackType
) As Boolean
```

**C++**<br />
``` C++
protected:
virtual bool OnInterruptTick(
	GameLiving^ attacker, 
	AttackData.eAttackType attackType
) override
```

**F#**<br />
``` F#
abstract OnInterruptTick : 
        attacker : GameLiving * 
        attackType : AttackData.eAttackType -> bool 
override OnInterruptTick : 
        attacker : GameLiving * 
        attackType : AttackData.eAttackType -> bool 
```


#### Parameters
&nbsp;<dl><dt>attacker</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="attacker"/> documentation for "M:DOL.GS.GamePlayer.OnInterruptTick(DOL.GS.GameLiving,DOL.GS.AttackData.eAttackType)"\]</dd><dt>attackType</dt><dd>Type: <a href="T_DOL_GS_AttackData_eAttackType">DOL.GS.AttackData.eAttackType</a><br />\[Missing <param name="attackType"/> documentation for "M:DOL.GS.GamePlayer.OnInterruptTick(DOL.GS.GameLiving,DOL.GS.AttackData.eAttackType)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.GamePlayer.OnInterruptTick(DOL.GS.GameLiving,DOL.GS.AttackData.eAttackType)"\]

## See Also


#### Reference
<a href="T_DOL_GS_GamePlayer">GamePlayer Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />