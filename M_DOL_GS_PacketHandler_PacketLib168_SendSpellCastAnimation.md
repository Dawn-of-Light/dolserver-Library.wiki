# PacketLib168.SendSpellCastAnimation Method 
 

\[Missing <summary> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendSpellCastAnimation(DOL.GS.GameLiving,System.UInt16,System.UInt16)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void SendSpellCastAnimation(
	GameLiving spellCaster,
	ushort spellID,
	ushort castingTime
)
```

**VB**<br />
``` VB
Public Overridable Sub SendSpellCastAnimation ( 
	spellCaster As GameLiving,
	spellID As UShort,
	castingTime As UShort
)
```

**C++**<br />
``` C++
public:
virtual void SendSpellCastAnimation(
	GameLiving^ spellCaster, 
	unsigned short spellID, 
	unsigned short castingTime
)
```

**F#**<br />
``` F#
abstract SendSpellCastAnimation : 
        spellCaster : GameLiving * 
        spellID : uint16 * 
        castingTime : uint16 -> unit 
override SendSpellCastAnimation : 
        spellCaster : GameLiving * 
        spellID : uint16 * 
        castingTime : uint16 -> unit 
```


#### Parameters
&nbsp;<dl><dt>spellCaster</dt><dd>Type: <a href="T_DOL_GS_GameLiving">DOL.GS.GameLiving</a><br />\[Missing <param name="spellCaster"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendSpellCastAnimation(DOL.GS.GameLiving,System.UInt16,System.UInt16)"\]</dd><dt>spellID</dt><dd>Type: System.UInt16<br />\[Missing <param name="spellID"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendSpellCastAnimation(DOL.GS.GameLiving,System.UInt16,System.UInt16)"\]</dd><dt>castingTime</dt><dd>Type: System.UInt16<br />\[Missing <param name="castingTime"/> documentation for "M:DOL.GS.PacketHandler.PacketLib168.SendSpellCastAnimation(DOL.GS.GameLiving,System.UInt16,System.UInt16)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_PacketHandler_IPacketLib_SendSpellCastAnimation">IPacketLib.SendSpellCastAnimation(GameLiving, UInt16, UInt16)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PacketHandler_PacketLib168">PacketLib168 Class</a><br /><a href="N_DOL_GS_PacketHandler">DOL.GS.PacketHandler Namespace</a><br />