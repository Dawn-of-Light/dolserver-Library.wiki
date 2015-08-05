# NormalServerRules.IsSameRealm Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.NormalServerRules.IsSameRealm(DOL.GS.GameLiving,DOL.GS.GameLiving,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override bool IsSameRealm(
	GameLiving source,
	GameLiving target,
	bool quiet
)
```

**VB**<br />
``` VB
Public Overrides Function IsSameRealm ( 
	source As GameLiving,
	target As GameLiving,
	quiet As Boolean
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsSameRealm(
	GameLiving^ source, 
	GameLiving^ target, 
	bool quiet
) override
```

**F#**<br />
``` F#
abstract IsSameRealm : 
        source : GameLiving * 
        target : GameLiving * 
        quiet : bool -> bool 
override IsSameRealm : 
        source : GameLiving * 
        target : GameLiving * 
        quiet : bool -> bool 
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="source"/> documentation for "M:DOL.GS.ServerRules.NormalServerRules.IsSameRealm(DOL.GS.GameLiving,DOL.GS.GameLiving,System.Boolean)"\]</dd><dt>target</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="target"/> documentation for "M:DOL.GS.ServerRules.NormalServerRules.IsSameRealm(DOL.GS.GameLiving,DOL.GS.GameLiving,System.Boolean)"\]</dd><dt>quiet</dt><dd>Type: System.Boolean<br />\[Missing <param name="quiet"/> documentation for "M:DOL.GS.ServerRules.NormalServerRules.IsSameRealm(DOL.GS.GameLiving,DOL.GS.GameLiving,System.Boolean)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.ServerRules.NormalServerRules.IsSameRealm(DOL.GS.GameLiving,DOL.GS.GameLiving,System.Boolean)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_IsSameRealm">IServerRules.IsSameRealm(GameLiving, GameLiving, Boolean)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_NormalServerRules">NormalServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />