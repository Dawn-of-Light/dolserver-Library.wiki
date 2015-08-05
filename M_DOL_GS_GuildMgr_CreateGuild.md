# GuildMgr.CreateGuild Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GuildMgr.CreateGuild(DOL.GS.eRealm,System.String,DOL.GS.GamePlayer)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static Guild CreateGuild(
	eRealm realm,
	string guildName,
	GamePlayer creator = null
)
```

**VB**<br />
``` VB
Public Shared Function CreateGuild ( 
	realm As eRealm,
	guildName As String,
	Optional creator As GamePlayer = Nothing
) As Guild
```

**C++**<br />
``` C++
public:
static Guild^ CreateGuild(
	eRealm realm, 
	String^ guildName, 
	GamePlayer^ creator = nullptr
)
```

**F#**<br />
``` F#
static member CreateGuild : 
        realm : eRealm * 
        guildName : string * 
        ?creator : GamePlayer 
(* Defaults:
        let _creator = defaultArg creator null
*)
-> Guild 

```


#### Parameters
&nbsp;<dl><dt>realm</dt><dd>Type: <a href="T_DOL_GS_eRealm">DOL.GS.eRealm</a><br />\[Missing <param name="realm"/> documentation for "M:DOL.GS.GuildMgr.CreateGuild(DOL.GS.eRealm,System.String,DOL.GS.GamePlayer)"\]</dd><dt>guildName</dt><dd>Type: System.String<br />\[Missing <param name="guildName"/> documentation for "M:DOL.GS.GuildMgr.CreateGuild(DOL.GS.eRealm,System.String,DOL.GS.GamePlayer)"\]</dd><dt>creator (Optional)</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="creator"/> documentation for "M:DOL.GS.GuildMgr.CreateGuild(DOL.GS.eRealm,System.String,DOL.GS.GamePlayer)"\]</dd></dl>

#### Return Value
Type: <a href="T_DOL_GS_Guild">Guild</a><br />\[Missing <returns> documentation for "M:DOL.GS.GuildMgr.CreateGuild(DOL.GS.eRealm,System.String,DOL.GS.GamePlayer)"\]

## See Also


#### Reference
<a href="T_DOL_GS_GuildMgr">GuildMgr Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />