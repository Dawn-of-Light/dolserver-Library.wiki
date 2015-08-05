# SpellHelper.EffectsOnTarget Method (GameLiving, ISpellHandler)
 

\[Missing <summary> documentation for "M:DOL.GS.Spells.SpellHelper.EffectsOnTarget(DOL.GS.GameLiving,DOL.GS.Spells.ISpellHandler)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Spells">DOL.GS.Spells</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private static IEnumerable<GameSpellEffect> EffectsOnTarget(
	this GameLiving target,
	ISpellHandler spellHandler
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Private Shared Function EffectsOnTarget ( 
	target As GameLiving,
	spellHandler As ISpellHandler
) As IEnumerable(Of GameSpellEffect)
```

**C++**<br />
``` C++
private:
[ExtensionAttribute]
static IEnumerable<GameSpellEffect^>^ EffectsOnTarget(
	GameLiving^ target, 
	ISpellHandler^ spellHandler
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
private static member EffectsOnTarget : 
        target : GameLiving * 
        spellHandler : ISpellHandler -> IEnumerable<GameSpellEffect> 

```


#### Parameters
&nbsp;<dl><dt>target</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="target"/> documentation for "M:DOL.GS.Spells.SpellHelper.EffectsOnTarget(DOL.GS.GameLiving,DOL.GS.Spells.ISpellHandler)"\]</dd><dt>spellHandler</dt><dd>Type: <a href="T_DOL_GS_Spells_ISpellHandler">DOL.GS.Spells.ISpellHandler</a><br />\[Missing <param name="spellHandler"/> documentation for "M:DOL.GS.Spells.SpellHelper.EffectsOnTarget(DOL.GS.GameLiving,DOL.GS.Spells.ISpellHandler)"\]</dd></dl>

#### Return Value
Type: IEnumerable(<a href="T_DOL_GS_Effects_GameSpellEffect">GameSpellEffect</a>)<br />\[Missing <returns> documentation for "M:DOL.GS.Spells.SpellHelper.EffectsOnTarget(DOL.GS.GameLiving,DOL.GS.Spells.ISpellHandler)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_DOL_GS_GameLiving">GameLiving</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_Spells_SpellHelper">SpellHelper Class</a><br /><a href="Overload_DOL_GS_Spells_SpellHelper_EffectsOnTarget">EffectsOnTarget Overload</a><br /><a href="N_DOL_GS_Spells">DOL.GS.Spells Namespace</a><br />