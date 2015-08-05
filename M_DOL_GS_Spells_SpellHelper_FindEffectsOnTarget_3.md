# SpellHelper.FindEffectsOnTarget Method (GameLiving, String, String)
 

\[Missing <summary> documentation for "M:DOL.GS.Spells.SpellHelper.FindEffectsOnTarget(DOL.GS.GameLiving,System.String,System.String)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_Spells">DOL.GS.Spells</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static List<GameSpellEffect> FindEffectsOnTarget(
	this GameLiving target,
	string spellType,
	string spellName
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FindEffectsOnTarget ( 
	target As GameLiving,
	spellType As String,
	spellName As String
) As List(Of GameSpellEffect)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static List<GameSpellEffect^>^ FindEffectsOnTarget(
	GameLiving^ target, 
	String^ spellType, 
	String^ spellName
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member FindEffectsOnTarget : 
        target : GameLiving * 
        spellType : string * 
        spellName : string -> List<GameSpellEffect> 

```


#### Parameters
&nbsp;<dl><dt>target</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="target"/> documentation for "M:DOL.GS.Spells.SpellHelper.FindEffectsOnTarget(DOL.GS.GameLiving,System.String,System.String)"\]</dd><dt>spellType</dt><dd>Type: System.String<br />\[Missing <param name="spellType"/> documentation for "M:DOL.GS.Spells.SpellHelper.FindEffectsOnTarget(DOL.GS.GameLiving,System.String,System.String)"\]</dd><dt>spellName</dt><dd>Type: System.String<br />\[Missing <param name="spellName"/> documentation for "M:DOL.GS.Spells.SpellHelper.FindEffectsOnTarget(DOL.GS.GameLiving,System.String,System.String)"\]</dd></dl>

#### Return Value
Type: List(<a href="T_DOL_GS_Effects_GameSpellEffect">GameSpellEffect</a>)<br />\[Missing <returns> documentation for "M:DOL.GS.Spells.SpellHelper.FindEffectsOnTarget(DOL.GS.GameLiving,System.String,System.String)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_DOL_GS_GameLiving">GameLiving</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_Spells_SpellHelper">SpellHelper Class</a><br /><a href="Overload_DOL_GS_Spells_SpellHelper_FindEffectsOnTarget">FindEffectsOnTarget Overload</a><br /><a href="N_DOL_GS_Spells">DOL.GS.Spells Namespace</a><br />