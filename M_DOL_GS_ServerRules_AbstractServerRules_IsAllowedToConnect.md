# AbstractServerRules.IsAllowedToConnect Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToConnect(DOL.GS.GameClient,System.String)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual bool IsAllowedToConnect(
	GameClient client,
	string username
)
```

**VB**<br />
``` VB
Public Overridable Function IsAllowedToConnect ( 
	client As GameClient,
	username As String
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool IsAllowedToConnect(
	GameClient^ client, 
	String^ username
)
```

**F#**<br />
``` F#
abstract IsAllowedToConnect : 
        client : GameClient * 
        username : string -> bool 
override IsAllowedToConnect : 
        client : GameClient * 
        username : string -> bool 
```


#### Parameters
&nbsp;<dl><dt>client</dt><dd>Type: <a href="T_DOL_GS_GameClient">DOL.GS.GameClient</a><br />\[Missing <param name="client"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToConnect(DOL.GS.GameClient,System.String)"\]</dd><dt>username</dt><dd>Type: System.String<br />\[Missing <param name="username"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToConnect(DOL.GS.GameClient,System.String)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.IsAllowedToConnect(DOL.GS.GameClient,System.String)"\]

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_IsAllowedToConnect">IServerRules.IsAllowedToConnect(GameClient, String)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />