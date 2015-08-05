# GainedExperienceEventArgs Constructor 
 

Initializes a new instance of the <a href="T_DOL_Events_GainedExperienceEventArgs">GainedExperienceEventArgs</a> class

**Namespace:**&nbsp;<a href="N_DOL_Events">DOL.Events</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public GainedExperienceEventArgs(
	long expBase,
	long expCampBonus,
	long expGroupBonus,
	long expOutpostBonus,
	bool sendMessage,
	bool allowMultiply,
	GameLiving.eXPSource xpSource
)
```

**VB**<br />
``` VB
Public Sub New ( 
	expBase As Long,
	expCampBonus As Long,
	expGroupBonus As Long,
	expOutpostBonus As Long,
	sendMessage As Boolean,
	allowMultiply As Boolean,
	xpSource As GameLiving.eXPSource
)
```

**C++**<br />
``` C++
public:
GainedExperienceEventArgs(
	long long expBase, 
	long long expCampBonus, 
	long long expGroupBonus, 
	long long expOutpostBonus, 
	bool sendMessage, 
	bool allowMultiply, 
	GameLiving.eXPSource xpSource
)
```

**F#**<br />
``` F#
new : 
        expBase : int64 * 
        expCampBonus : int64 * 
        expGroupBonus : int64 * 
        expOutpostBonus : int64 * 
        sendMessage : bool * 
        allowMultiply : bool * 
        xpSource : GameLiving.eXPSource -> GainedExperienceEventArgs
```


#### Parameters
&nbsp;<dl><dt>expBase</dt><dd>Type: System.Int64<br />\[Missing <param name="expBase"/> documentation for "M:DOL.Events.GainedExperienceEventArgs.#ctor(System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,DOL.GS.GameLiving.eXPSource)"\]</dd><dt>expCampBonus</dt><dd>Type: System.Int64<br />\[Missing <param name="expCampBonus"/> documentation for "M:DOL.Events.GainedExperienceEventArgs.#ctor(System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,DOL.GS.GameLiving.eXPSource)"\]</dd><dt>expGroupBonus</dt><dd>Type: System.Int64<br />\[Missing <param name="expGroupBonus"/> documentation for "M:DOL.Events.GainedExperienceEventArgs.#ctor(System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,DOL.GS.GameLiving.eXPSource)"\]</dd><dt>expOutpostBonus</dt><dd>Type: System.Int64<br />\[Missing <param name="expOutpostBonus"/> documentation for "M:DOL.Events.GainedExperienceEventArgs.#ctor(System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,DOL.GS.GameLiving.eXPSource)"\]</dd><dt>sendMessage</dt><dd>Type: System.Boolean<br />\[Missing <param name="sendMessage"/> documentation for "M:DOL.Events.GainedExperienceEventArgs.#ctor(System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,DOL.GS.GameLiving.eXPSource)"\]</dd><dt>allowMultiply</dt><dd>Type: System.Boolean<br />\[Missing <param name="allowMultiply"/> documentation for "M:DOL.Events.GainedExperienceEventArgs.#ctor(System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,DOL.GS.GameLiving.eXPSource)"\]</dd><dt>xpSource</dt><dd>Type: <a href="T_DOL_GS_GameLiving_eXPSource">DOL.GS.GameLiving.eXPSource</a><br />\[Missing <param name="xpSource"/> documentation for "M:DOL.Events.GainedExperienceEventArgs.#ctor(System.Int64,System.Int64,System.Int64,System.Int64,System.Boolean,System.Boolean,DOL.GS.GameLiving.eXPSource)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_Events_GainedExperienceEventArgs">GainedExperienceEventArgs Class</a><br /><a href="N_DOL_Events">DOL.Events Namespace</a><br />