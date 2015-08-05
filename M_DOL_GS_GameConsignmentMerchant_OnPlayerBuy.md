# GameConsignmentMerchant.OnPlayerBuy Method 
 

\[Missing <summary> documentation for "M:DOL.GS.GameConsignmentMerchant.OnPlayerBuy(DOL.GS.GamePlayer,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public virtual void OnPlayerBuy(
	GamePlayer player,
	eInventorySlot fromClientSlot,
	eInventorySlot toClientSlot,
	bool usingMarketExplorer = false
)
```

**VB**<br />
``` VB
Public Overridable Sub OnPlayerBuy ( 
	player As GamePlayer,
	fromClientSlot As eInventorySlot,
	toClientSlot As eInventorySlot,
	Optional usingMarketExplorer As Boolean = false
)
```

**C++**<br />
``` C++
public:
virtual void OnPlayerBuy(
	GamePlayer^ player, 
	eInventorySlot fromClientSlot, 
	eInventorySlot toClientSlot, 
	bool usingMarketExplorer = false
)
```

**F#**<br />
``` F#
abstract OnPlayerBuy : 
        player : GamePlayer * 
        fromClientSlot : eInventorySlot * 
        toClientSlot : eInventorySlot * 
        ?usingMarketExplorer : bool 
(* Defaults:
        let _usingMarketExplorer = defaultArg usingMarketExplorer false
*)
-> unit 
override OnPlayerBuy : 
        player : GamePlayer * 
        fromClientSlot : eInventorySlot * 
        toClientSlot : eInventorySlot * 
        ?usingMarketExplorer : bool 
(* Defaults:
        let _usingMarketExplorer = defaultArg usingMarketExplorer false
*)
-> unit 
```


#### Parameters
&nbsp;<dl><dt>player</dt><dd>Type: <a href="T_DOL_GS_GamePlayer">DOL.GS.GamePlayer</a><br />\[Missing <param name="player"/> documentation for "M:DOL.GS.GameConsignmentMerchant.OnPlayerBuy(DOL.GS.GamePlayer,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot,System.Boolean)"\]</dd><dt>fromClientSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="fromClientSlot"/> documentation for "M:DOL.GS.GameConsignmentMerchant.OnPlayerBuy(DOL.GS.GamePlayer,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot,System.Boolean)"\]</dd><dt>toClientSlot</dt><dd>Type: <a href="T_DOL_GS_eInventorySlot">DOL.GS.eInventorySlot</a><br />\[Missing <param name="toClientSlot"/> documentation for "M:DOL.GS.GameConsignmentMerchant.OnPlayerBuy(DOL.GS.GamePlayer,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot,System.Boolean)"\]</dd><dt>usingMarketExplorer (Optional)</dt><dd>Type: System.Boolean<br />\[Missing <param name="usingMarketExplorer"/> documentation for "M:DOL.GS.GameConsignmentMerchant.OnPlayerBuy(DOL.GS.GamePlayer,DOL.GS.eInventorySlot,DOL.GS.eInventorySlot,System.Boolean)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_GameConsignmentMerchant">GameConsignmentMerchant Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />