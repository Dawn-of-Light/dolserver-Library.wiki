# SpellHelper.FindStaticEffectsOnTarget Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Spells.SpellHelper.FindStaticEffectsOnTarget(DOL.GS.GameLiving,System.Type)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Spells">DOL.GS.Spells</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static List<IGameEffect> FindStaticEffectsOnTarget(
	this GameLiving target,
	Type effectType
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FindStaticEffectsOnTarget ( 
	target As GameLiving,
	effectType As Type
) As List(Of IGameEffect)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static List<IGameEffect^>^ FindStaticEffectsOnTarget(
	GameLiving^ target, 
	Type^ effectType
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member FindStaticEffectsOnTarget : 
        target : GameLiving * 
        effectType : Type -> List<IGameEffect> 

```


#### Parameters
&nbsp;<dl><dt>target</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="target"/> documentation for "M:DOL.GS.Spells.SpellHelper.FindStaticEffectsOnTarget(DOL.GS.GameLiving,System.Type)"\]</dd><dt>effectType</dt><dd>Type: System.Type<br />\[Missing <param name="effectType"/> documentation for "M:DOL.GS.Spells.SpellHelper.FindStaticEffectsOnTarget(DOL.GS.GameLiving,System.Type)"\]</dd></dl>

#### Return Value
Type: List(<a href="T_DOL_GS_Effects_IGameEffect">IGameEffect</a>)<br />\[Missing <returns> documentation for "M:DOL.GS.Spells.SpellHelper.FindStaticEffectsOnTarget(DOL.GS.GameLiving,System.Type)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_DOL_GS_GameLiving">GameLiving</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_Spells_SpellHelper">SpellHelper Class</a><br /><a href="N_DOL_GS_Spells">DOL.GS.Spells Namespace</a><br />