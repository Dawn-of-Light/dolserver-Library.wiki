# AbstractServerRules.BuyHousingItem Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.BuyHousingItem(DOL.GS.GamePlayer,System.UInt16,System.Byte,DOL.GS.PacketHandler.eMerchantWindowType)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void BuyHousingItem(
	GamePlayer player,
	ushort slot,
	byte count,
	eMerchantWindowType merchantType
)
```

**VB**<br />
``` VB
Public Overridable Sub BuyHousingItem ( 
	player As GamePlayer,
	slot As UShort,
	count As Byte,
	merchantType As eMerchantWindowType
)
```

**C++**<br />
``` C++
public:
virtual void BuyHousingItem(
	GamePlayer^ player, 
	unsigned short slot, 
	unsigned char count, 
	eMerchantWindowType merchantType
)
```

**F#**<br />
``` F#
abstract BuyHousingItem : 
        player : GamePlayer * 
        slot : uint16 * 
        count : byte * 
        merchantType : eMerchantWindowType -> unit 
override BuyHousingItem : 
        player : GamePlayer * 
        slot : uint16 * 
        count : byte * 
        merchantType : eMerchantWindowType -> unit 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.BuyHousingItem(DOL.GS.GamePlayer,System.UInt16,System.Byte,DOL.GS.PacketHandler.eMerchantWindowType)"\]</dd><dt>slot</dt><dd>Type: System.UInt16<br />\[Missing <param name="slot"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.BuyHousingItem(DOL.GS.GamePlayer,System.UInt16,System.Byte,DOL.GS.PacketHandler.eMerchantWindowType)"\]</dd><dt>count</dt><dd>Type: System.Byte<br />\[Missing <param name="count"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.BuyHousingItem(DOL.GS.GamePlayer,System.UInt16,System.Byte,DOL.GS.PacketHandler.eMerchantWindowType)"\]</dd><dt>merchantType</dt><dd>Type: <a href="T_DOL_GS_PacketHandler_eMerchantWindowType">DOL.GS.PacketHandler.eMerchantWindowType</a><br />\[Missing <param name="merchantType"/> documentation for "M:DOL.GS.ServerRules.AbstractServerRules.BuyHousingItem(DOL.GS.GamePlayer,System.UInt16,System.Byte,DOL.GS.PacketHandler.eMerchantWindowType)"\]</dd></dl>

#### Implements
<a href="M_DOL_GS_ServerRules_IServerRules_BuyHousingItem">IServerRules.BuyHousingItem(GamePlayer, UInt16, Byte, eMerchantWindowType)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_ServerRules_AbstractServerRules">AbstractServerRules Class</a><br /><a href="N_DOL_GS_ServerRules">DOL.GS.ServerRules Namespace</a><br />