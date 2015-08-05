# ConsolePacketLib.SendPlayerDied Method 
 

\[Missing <summary> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendPlayerDied(DOL.GS.GamePlayer,DOL.GS.GameObject)"\]

**Namespace:**&nbsp;<a href="N_DOLGameServerConsole">DOLGameServerConsole</a><br />**Assembly:**&nbsp;DOLServer (in DOLServer.exe) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public void SendPlayerDied(
	GamePlayer killedPlayer,
	GameObject killer
)
```

**VB**<br />
``` VB
Public Sub SendPlayerDied ( 
	killedPlayer As GamePlayer,
	killer As GameObject
)
```

**C++**<br />
``` C++
public:
virtual void SendPlayerDied(
	GamePlayer^ killedPlayer, 
	GameObject^ killer
) sealed
```

**F#**<br />
``` F#
abstract SendPlayerDied : 
        killedPlayer : GamePlayer * 
        killer : GameObject -> unit 
override SendPlayerDied : 
        killedPlayer : GamePlayer * 
        killer : GameObject -> unit 
```


#### Parameters
&nbsp;<dl><dt>killedPlayer</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="killedPlayer"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendPlayerDied(DOL.GS.GamePlayer,DOL.GS.GameObject)"\]</dd><dt>killer</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="killer"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendPlayerDied(DOL.GS.GamePlayer,DOL.GS.GameObject)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendPlayerDied">IPacketLib.SendPlayerDied(GamePlayer, GameObject)</a><br />

## See Also


#### Reference
<a href="T_DOLGameServerConsole_ConsolePacketLib">ConsolePacketLib Class</a><br /><a href="N_DOLGameServerConsole">DOLGameServerConsole Namespace</a><br />