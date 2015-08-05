# GameLiving.MakeAttack Method (GameObject, InventoryItem, Style, Double, Int32, Boolean, Boolean)
 

\[Missing <summary> documentation for "M:DOL.GS.GameLiving.MakeAttack(DOL.GS.GameObject,DOL.Database.InventoryItem,DOL.GS.Styles.Style,System.Double,System.Int32,System.Boolean,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
protected virtual AttackData MakeAttack(
	GameObject target,
	InventoryItem weapon,
	Style style,
	double effectiveness,
	int interruptDuration,
	bool dualWield,
	bool ignoreLOS
)
```

**VB**<br />
``` VB
Protected Overridable Function MakeAttack ( 
	target As GameObject,
	weapon As InventoryItem,
	style As Style,
	effectiveness As Double,
	interruptDuration As Integer,
	dualWield As Boolean,
	ignoreLOS As Boolean
) As AttackData
```

**C++**<br />
``` C++
protected:
virtual AttackData^ MakeAttack(
	GameObject^ target, 
	InventoryItem^ weapon, 
	Style^ style, 
	double effectiveness, 
	int interruptDuration, 
	bool dualWield, 
	bool ignoreLOS
)
```

**F#**<br />
``` F#
abstract MakeAttack : 
        target : GameObject * 
        weapon : InventoryItem * 
        style : Style * 
        effectiveness : float * 
        interruptDuration : int * 
        dualWield : bool * 
        ignoreLOS : bool -> AttackData 
override MakeAttack : 
        target : GameObject * 
        weapon : InventoryItem * 
        style : Style * 
        effectiveness : float * 
        interruptDuration : int * 
        dualWield : bool * 
        ignoreLOS : bool -> AttackData 
```


#### Parameters
&nbsp;<dl><dt>target</dt><dd>Type: <a href="T_DOL_GS_GameObject">DOL.GS.GameObject</a><br />\[Missing <param name="target"/> documentation for "M:DOL.GS.GameLiving.MakeAttack(DOL.GS.GameObject,DOL.Database.InventoryItem,DOL.GS.Styles.Style,System.Double,System.Int32,System.Boolean,System.Boolean)"\]</dd><dt>weapon</dt><dd>Type: <a href="T_DOL_Database_InventoryItem">DOL.Database.InventoryItem</a><br />\[Missing <param name="weapon"/> documentation for "M:DOL.GS.GameLiving.MakeAttack(DOL.GS.GameObject,DOL.Database.InventoryItem,DOL.GS.Styles.Style,System.Double,System.Int32,System.Boolean,System.Boolean)"\]</dd><dt>style</dt><dd>Type: <a href="T_DOL_GS_Styles_Style">DOL.GS.Styles.Style</a><br />\[Missing <param name="style"/> documentation for "M:DOL.GS.GameLiving.MakeAttack(DOL.GS.GameObject,DOL.Database.InventoryItem,DOL.GS.Styles.Style,System.Double,System.Int32,System.Boolean,System.Boolean)"\]</dd><dt>effectiveness</dt><dd>Type: System.Double<br />\[Missing <param name="effectiveness"/> documentation for "M:DOL.GS.GameLiving.MakeAttack(DOL.GS.GameObject,DOL.Database.InventoryItem,DOL.GS.Styles.Style,System.Double,System.Int32,System.Boolean,System.Boolean)"\]</dd><dt>interruptDuration</dt><dd>Type: System.Int32<br />\[Missing <param name="interruptDuration"/> documentation for "M:DOL.GS.GameLiving.MakeAttack(DOL.GS.GameObject,DOL.Database.InventoryItem,DOL.GS.Styles.Style,System.Double,System.Int32,System.Boolean,System.Boolean)"\]</dd><dt>dualWield</dt><dd>Type: System.Boolean<br />\[Missing <param name="dualWield"/> documentation for "M:DOL.GS.GameLiving.MakeAttack(DOL.GS.GameObject,DOL.Database.InventoryItem,DOL.GS.Styles.Style,System.Double,System.Int32,System.Boolean,System.Boolean)"\]</dd><dt>ignoreLOS</dt><dd>Type: System.Boolean<br />\[Missing <param name="ignoreLOS"/> documentation for "M:DOL.GS.GameLiving.MakeAttack(DOL.GS.GameObject,DOL.Database.InventoryItem,DOL.GS.Styles.Style,System.Double,System.Int32,System.Boolean,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="T_DOL_GS_AttackData">AttackData</a><br />\[Missing <returns> documentation for "M:DOL.GS.GameLiving.MakeAttack(DOL.GS.GameObject,DOL.Database.InventoryItem,DOL.GS.Styles.Style,System.Double,System.Int32,System.Boolean,System.Boolean)"\]

## See Also


#### Reference
<a href="T_DOL_GS_GameLiving">GameLiving Class</a><br /><a href="Overload_DOL_GS_GameLiving_MakeAttack">MakeAttack Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />