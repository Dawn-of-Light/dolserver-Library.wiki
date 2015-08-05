# WorldMgr.GuessClientByPlayerNameAndRealm Method 
 

\[Missing <summary> documentation for "M:DOL.GS.WorldMgr.GuessClientByPlayerNameAndRealm(System.String,DOL.GS.eRealm,System.Boolean,System.Int32@)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static GameClient GuessClientByPlayerNameAndRealm(
	string playerName,
	eRealm realm,
	bool activeRequired,
	out int result
)
```

**VB**<br />
``` VB
Public Shared Function GuessClientByPlayerNameAndRealm ( 
	playerName As String,
	realm As eRealm,
	activeRequired As Boolean,
	<OutAttribute> ByRef result As Integer
) As GameClient
```

**C++**<br />
``` C++
public:
static GameClient^ GuessClientByPlayerNameAndRealm(
	String^ playerName, 
	eRealm realm, 
	bool activeRequired, 
	[OutAttribute] int% result
)
```

**F#**<br />
``` F#
static member GuessClientByPlayerNameAndRealm : 
        playerName : string * 
        realm : eRealm * 
        activeRequired : bool * 
        result : int byref -> GameClient 

```


#### Parameters
&nbsp;<dl><dt>playerName</dt><dd>Type: System.String<br />\[Missing <param name="playerName"/> documentation for "M:DOL.GS.WorldMgr.GuessClientByPlayerNameAndRealm(System.String,DOL.GS.eRealm,System.Boolean,System.Int32@)"\]</dd><dt>realm</dt><dd>Type: <a href="T_DOL_GS_eRealm">DOL.GS.eRealm</a><br />\[Missing <param name="realm"/> documentation for "M:DOL.GS.WorldMgr.GuessClientByPlayerNameAndRealm(System.String,DOL.GS.eRealm,System.Boolean,System.Int32@)"\]</dd><dt>activeRequired</dt><dd>Type: System.Boolean<br />\[Missing <param name="activeRequired"/> documentation for "M:DOL.GS.WorldMgr.GuessClientByPlayerNameAndRealm(System.String,DOL.GS.eRealm,System.Boolean,System.Int32@)"\]</dd><dt>result</dt><dd>Type: System.Int32<br />\[Missing <param name="result"/> documentation for "M:DOL.GS.WorldMgr.GuessClientByPlayerNameAndRealm(System.String,DOL.GS.eRealm,System.Boolean,System.Int32@)"\]</dd></dl>

#### Return Value
Type: <a href="T_DOL_GS_GameClient">GameClient</a><br />\[Missing <returns> documentation for "M:DOL.GS.WorldMgr.GuessClientByPlayerNameAndRealm(System.String,DOL.GS.eRealm,System.Boolean,System.Int32@)"\]

## See Also


#### Reference
<a href="T_DOL_GS_WorldMgr">WorldMgr Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />