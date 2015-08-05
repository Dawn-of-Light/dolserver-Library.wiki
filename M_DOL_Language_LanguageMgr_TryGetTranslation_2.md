# LanguageMgr.TryGetTranslation Method (String, GameClient, String, Object[])
 

\[Missing <summary> documentation for "M:DOL.Language.LanguageMgr.TryGetTranslation(System.String@,DOL.GS.GameClient,System.String,System.Object[])"\]

**Namespace:**&nbsp;<a href="N_DOL_Language">DOL.Language</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static bool TryGetTranslation(
	out string translation,
	GameClient client,
	string translationId,
	params Object[] args
)
```

**VB**<br />
``` VB
Public Shared Function TryGetTranslation ( 
	<OutAttribute> ByRef translation As String,
	client As GameClient,
	translationId As String,
	ParamArray args As Object()
) As Boolean
```

**C++**<br />
``` C++
public:
static bool TryGetTranslation(
	[OutAttribute] String^% translation, 
	GameClient^ client, 
	String^ translationId, 
	... array<Object^>^ args
)
```

**F#**<br />
``` F#
static member TryGetTranslation : 
        translation : string byref * 
        client : GameClient * 
        translationId : string * 
        args : Object[] -> bool 

```


#### Parameters
&nbsp;<dl><dt>translation</dt><dd>Type: System.String<br />\[Missing <param name="translation"/> documentation for "M:DOL.Language.LanguageMgr.TryGetTranslation(System.String@,DOL.GS.GameClient,System.String,System.Object[])"\]</dd><dt>client</dt><dd>Type: <a href="T_DOL_GS_GameClient">DOL.GS.GameClient</a><br />\[Missing <param name="client"/> documentation for "M:DOL.Language.LanguageMgr.TryGetTranslation(System.String@,DOL.GS.GameClient,System.String,System.Object[])"\]</dd><dt>translationId</dt><dd>Type: System.String<br />\[Missing <param name="translationId"/> documentation for "M:DOL.Language.LanguageMgr.TryGetTranslation(System.String@,DOL.GS.GameClient,System.String,System.Object[])"\]</dd><dt>args</dt><dd>Type: System.Object[]<br />\[Missing <param name="args"/> documentation for "M:DOL.Language.LanguageMgr.TryGetTranslation(System.String@,DOL.GS.GameClient,System.String,System.Object[])"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.Language.LanguageMgr.TryGetTranslation(System.String@,DOL.GS.GameClient,System.String,System.Object[])"\]

## See Also


#### Reference
<a href="T_DOL_Language_LanguageMgr">LanguageMgr Class</a><br /><a href="Overload_DOL_Language_LanguageMgr_TryGetTranslation">TryGetTranslation Overload</a><br /><a href="N_DOL_Language">DOL.Language Namespace</a><br />