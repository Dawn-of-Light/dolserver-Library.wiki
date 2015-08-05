# PropertyIndexer.Item Property (eProperty)
 

\[Missing <summary> documentation for "P:DOL.GS.PropertyCalc.PropertyIndexer.Item(DOL.GS.eProperty)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS_PropertyCalc">DOL.GS.PropertyCalc</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public int this[
	eProperty index
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	index As eProperty
) As Integer
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property int default[eProperty index] {
	int get (eProperty index) sealed;
	void set (eProperty index, int value) sealed;
}
```

**F#**<br />
``` F#
abstract Item : int with get, set
override Item : int with get, set
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="T_DOL_GS_eProperty">DOL.GS.eProperty</a><br /></dd></dl>

#### Property Value
Type: Int32

#### Implements
<a href="P_DOL_GS_PropertyCalc_IPropertyIndexer_Item">IPropertyIndexer.Item(eProperty)</a><br />

## See Also


#### Reference
<a href="T_DOL_GS_PropertyCalc_PropertyIndexer">PropertyIndexer Class</a><br /><a href="Overload_DOL_GS_PropertyCalc_PropertyIndexer_Item">Item Overload</a><br /><a href="N_DOL_GS_PropertyCalc">DOL.GS.PropertyCalc Namespace</a><br />