# ConsolePacketLib.SendPetWindow Method 
 

\[Missing <summary> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendPetWindow(DOL.GS.GameLiving,DOL.GS.PacketHandler.ePetWindowAction,DOL.AI.Brain.eAggressionState,DOL.AI.Brain.eWalkState)"\]

**Namespace:**&nbsp;<a href="N_DOLGameServerConsole">DOLGameServerConsole</a><br />**Assembly:**&nbsp;DOLServer (in DOLServer.exe) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public void SendPetWindow(
	GameLiving pet,
	ePetWindowAction windowAction,
	eAggressionState aggroState,
	eWalkState walkState
)
```

**VB**<br />
``` VB
Public Sub SendPetWindow ( 
	pet As GameLiving,
	windowAction As ePetWindowAction,
	aggroState As eAggressionState,
	walkState As eWalkState
)
```

**C++**<br />
``` C++
public:
virtual void SendPetWindow(
	GameLiving^ pet, 
	ePetWindowAction windowAction, 
	eAggressionState aggroState, 
	eWalkState walkState
) sealed
```

**F#**<br />
``` F#
abstract SendPetWindow : 
        pet : GameLiving * 
        windowAction : ePetWindowAction * 
        aggroState : eAggressionState * 
        walkState : eWalkState -> unit 
override SendPetWindow : 
        pet : GameLiving * 
        windowAction : ePetWindowAction * 
        aggroState : eAggressionState * 
        walkState : eWalkState -> unit 
```


#### Parameters
&nbsp;<dl><dt>pet</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="pet"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendPetWindow(DOL.GS.GameLiving,DOL.GS.PacketHandler.ePetWindowAction,DOL.AI.Brain.eAggressionState,DOL.AI.Brain.eWalkState)"\]</dd><dt>windowAction</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_ePetWindowAction">DOL.GS.PacketHandler.ePetWindowAction</a><br />\[Missing <param name="windowAction"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendPetWindow(DOL.GS.GameLiving,DOL.GS.PacketHandler.ePetWindowAction,DOL.AI.Brain.eAggressionState,DOL.AI.Brain.eWalkState)"\]</dd><dt>aggroState</dt><dd>Type: <a href="T_DOL_AI_Brain_eAggressionState">DOL.AI.Brain.eAggressionState</a><br />\[Missing <param name="aggroState"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendPetWindow(DOL.GS.GameLiving,DOL.GS.PacketHandler.ePetWindowAction,DOL.AI.Brain.eAggressionState,DOL.AI.Brain.eWalkState)"\]</dd><dt>walkState</dt><dd>Type: <a href="T_DOL_AI_Brain_eWalkState">DOL.AI.Brain.eWalkState</a><br />\[Missing <param name="walkState"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendPetWindow(DOL.GS.GameLiving,DOL.GS.PacketHandler.ePetWindowAction,DOL.AI.Brain.eAggressionState,DOL.AI.Brain.eWalkState)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendPetWindow">IPacketLib.SendPetWindow(GameLiving, ePetWindowAction, eAggressionState, eWalkState)</a><br />

## See Also


#### Reference
<a href="T_DOLGameServerConsole_ConsolePacketLib">ConsolePacketLib Class</a><br /><a href="N_DOLGameServerConsole">DOLGameServerConsole Namespace</a><br />