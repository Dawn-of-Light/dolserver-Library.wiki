# ReaderWriterDictionary(*TKey*, *TValue*).CopyTo Method 
 

\[Missing <summary> documentation for "M:DOL.GS.ReaderWriterDictionary`2.CopyTo(System.Collections.Generic.KeyValuePair{`0,`1}[],System.Int32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	KeyValuePair<TKey, TValue>[] array,
	int index
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	array As KeyValuePair(Of TKey, TValue)(),
	index As Integer
)
```

**C++**<br />
``` C++
public:
virtual void CopyTo(
	array<KeyValuePair<TKey, TValue>>^ array, 
	int index
) sealed
```

**F#**<br />
``` F#
abstract CopyTo : 
        array : KeyValuePair<'TKey, 'TValue>[] * 
        index : int -> unit 
override CopyTo : 
        array : KeyValuePair<'TKey, 'TValue>[] * 
        index : int -> unit 
```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: System.Collections.Generic.KeyValuePair(<a href="T_DOL_GS_ReaderWriterDictionary_2">*TKey*</a>, <a href="T_DOL_GS_ReaderWriterDictionary_2">*TValue*</a>)[]<br />\[Missing <param name="array"/> documentation for "M:DOL.GS.ReaderWriterDictionary`2.CopyTo(System.Collections.Generic.KeyValuePair{`0,`1}[],System.Int32)"\]</dd><dt>index</dt><dd>Type: System.Int32<br />\[Missing <param name="index"/> documentation for "M:DOL.GS.ReaderWriterDictionary`2.CopyTo(System.Collections.Generic.KeyValuePair{`0,`1}[],System.Int32)"\]</dd></dl>

#### Implements
ICollection(T).CopyTo(T[], Int32)<br />

## See Also


#### Reference
<a href="T_DOL_GS_ReaderWriterDictionary_2">ReaderWriterDictionary(TKey, TValue) Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />