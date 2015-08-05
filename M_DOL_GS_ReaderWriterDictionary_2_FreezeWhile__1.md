# ReaderWriterDictionary(*TKey*, *TValue*).FreezeWhile(*N*) Method (Func(IDictionary(*TKey*, *TValue*), *N*))
 

\[Missing <summary> documentation for "M:DOL.GS.ReaderWriterDictionary`2.FreezeWhile``1(System.Func{System.Collections.Generic.IDictionary{`0,`1},``0})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public N FreezeWhile<N>(
	Func<IDictionary<TKey, TValue>, N> func
)

```

**VB**<br />
``` VB
Public Function FreezeWhile(Of N) ( 
	func As Func(Of IDictionary(Of TKey, TValue), N)
) As N
```

**C++**<br />
``` C++
public:
generic<typename N>
N FreezeWhile(
	Func<IDictionary<TKey, TValue>^, N>^ func
)
```

**F#**<br />
``` F#
member FreezeWhile : 
        func : Func<IDictionary<'TKey, 'TValue>, 'N> -> 'N 

```


#### Parameters
&nbsp;<dl><dt>func</dt><dd>Type: System.Func(IDictionary(<a href="T_DOL_GS_ReaderWriterDictionary_2">*TKey*</a>, <a href="T_DOL_GS_ReaderWriterDictionary_2">*TValue*</a>), *N*)<br />\[Missing <param name="func"/> documentation for "M:DOL.GS.ReaderWriterDictionary`2.FreezeWhile``1(System.Func{System.Collections.Generic.IDictionary{`0,`1},``0})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>N</dt><dd>\[Missing <typeparam name="N"/> documentation for "M:DOL.GS.ReaderWriterDictionary`2.FreezeWhile``1(System.Func{System.Collections.Generic.IDictionary{`0,`1},``0})"\]</dd></dl>

#### Return Value
Type: *N*<br />\[Missing <returns> documentation for "M:DOL.GS.ReaderWriterDictionary`2.FreezeWhile``1(System.Func{System.Collections.Generic.IDictionary{`0,`1},``0})"\]

## See Also


#### Reference
<a href="T_DOL_GS_ReaderWriterDictionary_2">ReaderWriterDictionary(TKey, TValue) Class</a><br /><a href="Overload_DOL_GS_ReaderWriterDictionary_2_FreezeWhile">FreezeWhile Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />