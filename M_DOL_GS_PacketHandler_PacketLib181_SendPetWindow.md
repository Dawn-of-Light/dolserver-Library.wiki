# PacketLib181.SendPetWindow Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib181.SendPetWindow(DOL.GS.GameLiving,DOL.GS.PacketHandler.ePetWindowAction,DOL.AI.Brain.eAggressionState,DOL.AI.Brain.eWalkState)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override void SendPetWindow(
	GameLiving pet,
	ePetWindowAction windowAction,
	eAggressionState aggroState,
	eWalkState walkState
)
```

**VB**<br />
``` VB
Public Overrides Sub SendPetWindow ( 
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
) override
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
&nbsp;<dl><dt>pet</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="pet"/> documentation for "M:DOL.GS.PacketHandler.PacketLib181.SendPetWindow(DOL.GS.GameLiving,DOL.GS.PacketHandler.ePetWindowAction,DOL.AI.Brain.eAggressionState,DOL.AI.Brain.eWalkState)"\]</dd><dt>windowAction</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_ePetWindowAction">DOL.GS.PacketHandler.ePetWindowAction</a><br />\[Missing <param name="windowAction"/> documentation for "M:DOL.GS.PacketHandler.PacketLib181.SendPetWindow(DOL.GS.GameLiving,DOL.GS.PacketHandler.ePetWindowAction,DOL.AI.Brain.eAggressionState,DOL.AI.Brain.eWalkState)"\]</dd><dt>aggroState</dt><dd>Type: <a href="T_DOL_AI_Brain_eAggressionState">DOL.AI.Brain.eAggressionState</a><br />\[Missing <param name="aggroState"/> documentation for "M:DOL.GS.PacketHandler.PacketLib181.SendPetWindow(DOL.GS.GameLiving,DOL.GS.PacketHandler.ePetWindowAction,DOL.AI.Brain.eAggressionState,DOL.AI.Brain.eWalkState)"\]</dd><dt>walkState</dt><dd>Type: <a href="T_DOL_AI_Brain_eWalkState">DOL.AI.Brain.eWalkState</a><br />\[Missing <param name="walkState"/> documentation for "M:DOL.GS.PacketHandler.PacketLib181.SendPetWindow(DOL.GS.GameLiving,DOL.GS.PacketHandler.ePetWindowAction,DOL.AI.Brain.eAggressionState,DOL.AI.Brain.eWalkState)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendPetWindow">IPacketLib.SendPetWindow(GameLiving, ePetWindowAction, eAggressionState, eWalkState)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib181">PacketLib181 Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />