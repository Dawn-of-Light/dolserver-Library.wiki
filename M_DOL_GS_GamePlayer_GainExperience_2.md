# GamePlayer.GainExperience Method (GameLiving.eXPSource, Int64, Int64, Int64, Int64, Boolean, Boolean, Boolean)
 

\[Missing <summary> documentation for "M:DOL.GS.GamePlayer.GainExperience(DOL.GS.GameLiving.eXPSource,System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override void GainExperience(
	GameLiving.eXPSource xpSource,
	long expTotal,
	long expCampBonus,
	long expGroupBonus,
	long expOutpostBonus,
	bool sendMessage,
	bool allowMultiply,
	bool notify
)
```

**VB**<br />
``` VB
Public Overrides Sub GainExperience ( 
	xpSource As GameLiving.eXPSource,
	expTotal As Long,
	expCampBonus As Long,
	expGroupBonus As Long,
	expOutpostBonus As Long,
	sendMessage As Boolean,
	allowMultiply As Boolean,
	notify As Boolean
)
```

**C++**<br />
``` C++
public:
virtual void GainExperience(
	GameLiving.eXPSource xpSource, 
	long long expTotal, 
	long long expCampBonus, 
	long long expGroupBonus, 
	long long expOutpostBonus, 
	bool sendMessage, 
	bool allowMultiply, 
	bool notify
) override
```

**F#**<br />
``` F#
abstract GainExperience : 
        xpSource : GameLiving.eXPSource * 
        expTotal : int64 * 
        expCampBonus : int64 * 
        expGroupBonus : int64 * 
        expOutpostBonus : int64 * 
        sendMessage : bool * 
        allowMultiply : bool * 
        notify : bool -> unit 
override GainExperience : 
        xpSource : GameLiving.eXPSource * 
        expTotal : int64 * 
        expCampBonus : int64 * 
        expGroupBonus : int64 * 
        expOutpostBonus : int64 * 
        sendMessage : bool * 
        allowMultiply : bool * 
        notify : bool -> unit 
```


#### Parameters
&nbsp;<dl><dt>xpSource</dt><dd>Type: <a href="T_DOL_GS_GameLiving_eXPSource">DOL.GS.GameLiving.eXPSource</a><br />\[Missing <param name="xpSource"/> documentation for "M:DOL.GS.GamePlayer.GainExperience(DOL.GS.GameLiving.eXPSource,System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,System.Boolean)"\]</dd><dt>expTotal</dt><dd>Type: System.Int64<br />\[Missing <param name="expTotal"/> documentation for "M:DOL.GS.GamePlayer.GainExperience(DOL.GS.GameLiving.eXPSource,System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,System.Boolean)"\]</dd><dt>expCampBonus</dt><dd>Type: System.Int64<br />\[Missing <param name="expCampBonus"/> documentation for "M:DOL.GS.GamePlayer.GainExperience(DOL.GS.GameLiving.eXPSource,System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,System.Boolean)"\]</dd><dt>expGroupBonus</dt><dd>Type: System.Int64<br />\[Missing <param name="expGroupBonus"/> documentation for "M:DOL.GS.GamePlayer.GainExperience(DOL.GS.GameLiving.eXPSource,System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,System.Boolean)"\]</dd><dt>expOutpostBonus</dt><dd>Type: System.Int64<br />\[Missing <param name="expOutpostBonus"/> documentation for "M:DOL.GS.GamePlayer.GainExperience(DOL.GS.GameLiving.eXPSource,System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,System.Boolean)"\]</dd><dt>sendMessage</dt><dd>Type: System.Boolean<br />\[Missing <param name="sendMessage"/> documentation for "M:DOL.GS.GamePlayer.GainExperience(DOL.GS.GameLiving.eXPSource,System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,System.Boolean)"\]</dd><dt>allowMultiply</dt><dd>Type: System.Boolean<br />\[Missing <param name="allowMultiply"/> documentation for "M:DOL.GS.GamePlayer.GainExperience(DOL.GS.GameLiving.eXPSource,System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,System.Boolean)"\]</dd><dt>notify</dt><dd>Type: System.Boolean<br />\[Missing <param name="notify"/> documentation for "M:DOL.GS.GamePlayer.GainExperience(DOL.GS.GameLiving.eXPSource,System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,System.Boolean)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_GamePlayer">GamePlayer Class</a><br /><a href="Overload_DOL_GS_GamePlayer_GainExperience">GainExperience Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />