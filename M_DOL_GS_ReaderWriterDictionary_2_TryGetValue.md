# ReaderWriterDictionary(*TKey*, *TValue*).TryGetValue Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ReaderWriterDictionary`2.TryGetValue(`0,`1@)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public bool TryGetValue(
	TKey key,
	out TValue value
)
```

**VB**<br />
``` VB
Public Function TryGetValue ( 
	key As TKey,
	<OutAttribute> ByRef value As TValue
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool TryGetValue(
	TKey key, 
	[OutAttribute] TValue% value
) sealed
```

**F#**<br />
``` F#
abstract TryGetValue : 
        key : 'TKey * 
        value : 'TValue byref -> bool 
override TryGetValue : 
        key : 'TKey * 
        value : 'TValue byref -> bool 
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_DOL_GS_ReaderWriterDictionary_2">*TKey*</a><br />\[Missing <param name="key"/> documentation for "M:DOL.GS.ReaderWriterDictionary`2.TryGetValue(`0,`1@)"\]</dd><dt>value</dt><dd>Type: <a href="T_DOL_GS_ReaderWriterDictionary_2">*TValue*</a><br />\[Missing <param name="value"/> documentation for "M:DOL.GS.ReaderWriterDictionary`2.TryGetValue(`0,`1@)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:DOL.GS.ReaderWriterDictionary`2.TryGetValue(`0,`1@)"\]

#### Implements
IDictionary(TKey, TValue).TryGetValue(TKey, TValue)<br />

## See Also


#### Reference
<a href="T_DOL_GS_ReaderWriterDictionary_2">ReaderWriterDictionary(TKey, TValue) Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />