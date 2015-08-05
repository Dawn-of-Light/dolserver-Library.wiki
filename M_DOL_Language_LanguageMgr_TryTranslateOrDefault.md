# LanguageMgr.TryTranslateOrDefault Method 
 

\[Missing <summary> documentation for "M:DOL.Language.LanguageMgr.TryTranslateOrDefault(DOL.GS.GamePlayer,System.String,System.String,System.Object[])"\]

**Namespace:**&nbsp;<a href="N_DOL_Language">DOL.Language</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static string TryTranslateOrDefault(
	this GamePlayer player,
	string missingDefault,
	string translationId,
	params Object[] args
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function TryTranslateOrDefault ( 
	player As GamePlayer,
	missingDefault As String,
	translationId As String,
	ParamArray args As Object()
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ TryTranslateOrDefault(
	GamePlayer^ player, 
	String^ missingDefault, 
	String^ translationId, 
	... array<Object^>^ args
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member TryTranslateOrDefault : 
        player : GamePlayer * 
        missingDefault : string * 
        translationId : string * 
        args : Object[] -> string 

```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.Language.LanguageMgr.TryTranslateOrDefault(DOL.GS.GamePlayer,System.String,System.String,System.Object[])"\]</dd><dt>missingDefault</dt><dd>Type: System.String<br />\[Missing <param name="missingDefault"/> documentation for "M:DOL.Language.LanguageMgr.TryTranslateOrDefault(DOL.GS.GamePlayer,System.String,System.String,System.Object[])"\]</dd><dt>translationId</dt><dd>Type: System.String<br />\[Missing <param name="translationId"/> documentation for "M:DOL.Language.LanguageMgr.TryTranslateOrDefault(DOL.GS.GamePlayer,System.String,System.String,System.Object[])"\]</dd><dt>args</dt><dd>Type: System.Object[]<br />\[Missing <param name="args"/> documentation for "M:DOL.Language.LanguageMgr.TryTranslateOrDefault(DOL.GS.GamePlayer,System.String,System.String,System.Object[])"\]</dd></dl>

#### Return Value
Type: String<br />\[Missing <returns> documentation for "M:DOL.Language.LanguageMgr.TryTranslateOrDefault(DOL.GS.GamePlayer,System.String,System.String,System.Object[])"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_DOL_GS_GamePlayer">GamePlayer</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_Language_LanguageMgr">LanguageMgr Class</a><br /><a href="N_DOL_Language">DOL.Language Namespace</a><br />