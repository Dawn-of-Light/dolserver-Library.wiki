# ConsolePacketLib.SendCombatAnimation Method 
 

\[Missing <summary> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]

**Namespace:**&nbsp;<a href="N_DOLGameServerConsole">DOLGameServerConsole</a><br />**Assembly:**&nbsp;DOLServer (in DOLServer.exe) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public void SendCombatAnimation(
	GameObject attacker,
	GameObject defender,
	ushort weaponID,
	ushort shieldID,
	int style,
	byte stance,
	byte result,
	byte targetHealthPercent
)
```

**VB**<br />
``` VB
Public Sub SendCombatAnimation ( 
	attacker As GameObject,
	defender As GameObject,
	weaponID As UShort,
	shieldID As UShort,
	style As Integer,
	stance As Byte,
	result As Byte,
	targetHealthPercent As Byte
)
```

**C++**<br />
``` C++
public:
virtual void SendCombatAnimation(
	GameObject^ attacker, 
	GameObject^ defender, 
	unsigned short weaponID, 
	unsigned short shieldID, 
	int style, 
	unsigned char stance, 
	unsigned char result, 
	unsigned char targetHealthPercent
) sealed
```

**F#**<br />
``` F#
abstract SendCombatAnimation : 
        attacker : GameObject * 
        defender : GameObject * 
        weaponID : uint16 * 
        shieldID : uint16 * 
        style : int * 
        stance : byte * 
        result : byte * 
        targetHealthPercent : byte -> unit 
override SendCombatAnimation : 
        attacker : GameObject * 
        defender : GameObject * 
        weaponID : uint16 * 
        shieldID : uint16 * 
        style : int * 
        stance : byte * 
        result : byte * 
        targetHealthPercent : byte -> unit 
```


#### Parameters
&nbsp;<dl><dt>attacker</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="attacker"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>defender</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="defender"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>weaponID</dt><dd>Type: System.UInt16<br />\[Missing <param name="weaponID"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>shieldID</dt><dd>Type: System.UInt16<br />\[Missing <param name="shieldID"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>style</dt><dd>Type: System.Int32<br />\[Missing <param name="style"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>stance</dt><dd>Type: System.Byte<br />\[Missing <param name="stance"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>result</dt><dd>Type: System.Byte<br />\[Missing <param name="result"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>targetHealthPercent</dt><dd>Type: System.Byte<br />\[Missing <param name="targetHealthPercent"/> documentation for "M:DOLGameServerConsole.ConsolePacketLib.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendCombatAnimation">IPacketLib.SendCombatAnimation(GameObject, GameObject, UInt16, UInt16, Int32, Byte, Byte, Byte)</a><br />

## See Also


#### Reference
<a href="T_DOLGameServerConsole_ConsolePacketLib">ConsolePacketLib Class</a><br /><a href="N_DOLGameServerConsole">DOLGameServerConsole Namespace</a><br />