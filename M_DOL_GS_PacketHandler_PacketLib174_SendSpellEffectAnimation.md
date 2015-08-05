# PacketLib174.SendSpellEffectAnimation Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib174.SendSpellEffectAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Boolean,System.Byte)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public override void SendSpellEffectAnimation(
	GameObject spellCaster,
	GameObject spellTarget,
	ushort spellid,
	ushort boltTime,
	bool noSound,
	byte success
)
```

**VB**<br />
``` VB
Public Overrides Sub SendSpellEffectAnimation ( 
	spellCaster As GameObject,
	spellTarget As GameObject,
	spellid As UShort,
	boltTime As UShort,
	noSound As Boolean,
	success As Byte
)
```

**C++**<br />
``` C++
public:
virtual void SendSpellEffectAnimation(
	GameObject^ spellCaster, 
	GameObject^ spellTarget, 
	unsigned short spellid, 
	unsigned short boltTime, 
	bool noSound, 
	unsigned char success
) override
```

**F#**<br />
``` F#
abstract SendSpellEffectAnimation : 
        spellCaster : GameObject * 
        spellTarget : GameObject * 
        spellid : uint16 * 
        boltTime : uint16 * 
        noSound : bool * 
        success : byte -> unit 
override SendSpellEffectAnimation : 
        spellCaster : GameObject * 
        spellTarget : GameObject * 
        spellid : uint16 * 
        boltTime : uint16 * 
        noSound : bool * 
        success : byte -> unit 
```


#### Parameters
&nbsp;<dl><dt>spellCaster</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="spellCaster"/> documentation for "M:DOL.GS.PacketHandler.PacketLib174.SendSpellEffectAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Boolean,System.Byte)"\]</dd><dt>spellTarget</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="spellTarget"/> documentation for "M:DOL.GS.PacketHandler.PacketLib174.SendSpellEffectAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Boolean,System.Byte)"\]</dd><dt>spellid</dt><dd>Type: System.UInt16<br />\[Missing <param name="spellid"/> documentation for "M:DOL.GS.PacketHandler.PacketLib174.SendSpellEffectAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Boolean,System.Byte)"\]</dd><dt>boltTime</dt><dd>Type: System.UInt16<br />\[Missing <param name="boltTime"/> documentation for "M:DOL.GS.PacketHandler.PacketLib174.SendSpellEffectAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Boolean,System.Byte)"\]</dd><dt>noSound</dt><dd>Type: System.Boolean<br />\[Missing <param name="noSound"/> documentation for "M:DOL.GS.PacketHandler.PacketLib174.SendSpellEffectAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Boolean,System.Byte)"\]</dd><dt>success</dt><dd>Type: System.Byte<br />\[Missing <param name="success"/> documentation for "M:DOL.GS.PacketHandler.PacketLib174.SendSpellEffectAnimation(DOL.GS.GameObject,DOL.GS.GameObject,System.UInt16,System.UInt16,System.Boolean,System.Byte)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendSpellEffectAnimation">IPacketLib.SendSpellEffectAnimation(GameObject, GameObject, UInt16, UInt16, Boolean, Byte)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib174">PacketLib174 Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />