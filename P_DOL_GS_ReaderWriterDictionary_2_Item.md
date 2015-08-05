# ReaderWriterDictionary(*TKey*, *TValue*).Item Property 
 

\[Missing <summary> documentation for "P:DOL.GS.ReaderWriterDictionary`2.Item(`0)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public TValue this[
	TKey key
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	key As TKey
) As TValue
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property TValue default[TKey key] {
	TValue get (TKey key) sealed;
	void set (TKey key, TValue value) sealed;
}
```

**F#**<br />
``` F#
abstract Item : 'TValue with get, set
override Item : 'TValue with get, set
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_DOL_GS_ReaderWriterDictionary_2">*TKey*</a><br /></dd></dl>

#### Property Value
Type: <a href="T_DOL_GS_ReaderWriterDictionary_2">*TValue*</a>

#### Implements
IDictionary(TKey, TValue).Item(TKey)<br />

## See Also


#### Reference
<a href="T_DOL_GS_ReaderWriterDictionary_2">ReaderWriterDictionary(TKey, TValue) Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />