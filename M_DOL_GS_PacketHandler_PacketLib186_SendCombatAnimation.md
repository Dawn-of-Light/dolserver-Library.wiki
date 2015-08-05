# PacketLib186.SendCombatAnimation Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib186.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override void SendCombatAnimation(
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
Public Overrides Sub SendCombatAnimation ( 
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
) override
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
&nbsp;<dl><dt>attacker</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="attacker"/> documentation for "M:DOL.GS.PacketHandler.PacketLib186.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>defender</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="defender"/> documentation for "M:DOL.GS.PacketHandler.PacketLib186.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>weaponID</dt><dd>Type: System.UInt16<br />\[Missing <param name="weaponID"/> documentation for "M:DOL.GS.PacketHandler.PacketLib186.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>shieldID</dt><dd>Type: System.UInt16<br />\[Missing <param name="shieldID"/> documentation for "M:DOL.GS.PacketHandler.PacketLib186.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>style</dt><dd>Type: System.Int32<br />\[Missing <param name="style"/> documentation for "M:DOL.GS.PacketHandler.PacketLib186.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>stance</dt><dd>Type: System.Byte<br />\[Missing <param name="stance"/> documentation for "M:DOL.GS.PacketHandler.PacketLib186.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>result</dt><dd>Type: System.Byte<br />\[Missing <param name="result"/> documentation for "M:DOL.GS.PacketHandler.PacketLib186.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd><dt>targetHealthPercent</dt><dd>Type: System.Byte<br />\[Missing <param name="targetHealthPercent"/> documentation for "M:DOL.GS.PacketHandler.PacketLib186.SendCombatAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Int32,System.Byte,System.Byte,System.Byte)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendCombatAnimation">IPacketLib.SendCombatAnimation(GameObject, GameObject, UInt16, UInt16, Int32, Byte, Byte, Byte)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib186">PacketLib186 Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />