# ISpellHandler.OnRestoredEffectExpires Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Spells.ISpellHandler.OnRestoredEffectExpires(DOL.GS.Effects.GameSpellEffect,System.Int32[],System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Spells">DOL.GS.Spells</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
int OnRestoredEffectExpires(
	GameSpellEffect effect,
	int[] RestoreVars,
	bool noMessages
)
```

**VB**<br />
``` VB
Function OnRestoredEffectExpires ( 
	effect As GameSpellEffect,
	RestoreVars As Integer(),
	noMessages As Boolean
) As Integer
```

**C++**<br />
``` C++
int OnRestoredEffectExpires(
	GameSpellEffect^ effect, 
	array<int>^ RestoreVars, 
	bool noMessages
)
```

**F#**<br />
``` F#
abstract OnRestoredEffectExpires : 
        effect : GameSpellEffect * 
        RestoreVars : int[] * 
        noMessages : bool -> int 

```


#### Parameters
&nbsp;<dl><dt>effect</dt><dd>Type: <a href="T_DOL_GS_Effects_GameSpellEffect">DOL.GS.Effects.GameSpellEffect</a><br />\[Missing <param name="effect"/> documentation for "M:DOL.GS.Spells.ISpellHandler.OnRestoredEffectExpires(DOL.GS.Effects.GameSpellEffect,System.Int32[],System.Boolean)"\]</dd><dt>RestoreVars</dt><dd>Type: System.Int32[]<br />\[Missing <param name="RestoreVars"/> documentation for "M:DOL.GS.Spells.ISpellHandler.OnRestoredEffectExpires(DOL.GS.Effects.GameSpellEffect,System.Int32[],System.Boolean)"\]</dd><dt>noMessages</dt><dd>Type: System.Boolean<br />\[Missing <param name="noMessages"/> documentation for "M:DOL.GS.Spells.ISpellHandler.OnRestoredEffectExpires(DOL.GS.Effects.GameSpellEffect,System.Int32[],System.Boolean)"\]</dd></dl>

#### Return Value
Type: Int32<br />\[Missing <returns> documentation for "M:DOL.GS.Spells.ISpellHandler.OnRestoredEffectExpires(DOL.GS.Effects.GameSpellEffect,System.Int32[],System.Boolean)"\]

## See Also


#### Reference
<a href="T_DOL_GS_Spells_ISpellHandler">ISpellHandler Interface</a><br /><a href="N_DOL_GS_Spells">DOL.GS.Spells Namespace</a><br />