# AbstractServerRules.IsAllowedToSpeak Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToSpeak(DOL.GS.GamePlayer,System.String)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool IsAllowedToSpeak(
	GamePlayer source,
	string communicationType
)
```

**VB**<br />
``` VB
Public Overridable Function IsAllowedToSpeak ( 
	source As GamePlayer,
	communicationType As String
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsAllowedToSpeak(
	GamePlayer^ source, 
	String^ communicationType
)
```

**F#**<br />
``` F#
abstract IsAllowedToSpeak : 
        source : GamePlayer * 
        communicationType : string -> bool 
override IsAllowedToSpeak : 
        source : GamePlayer * 
        communicationType : string -> bool 
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="source"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToSpeak(DOL.GS.GamePlayer,System.String)"\]</dd><dt>communicationType</dt><dd>Type: System.String<br />\[Missing <param name="communicationType"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToSpeak(DOL.GS.GamePlayer,System.String)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToSpeak(DOL.GS.GamePlayer,System.String)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_IsAllowedToSpeak">IServerRules.IsAllowedToSpeak(GamePlayer, String)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />