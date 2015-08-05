# ReaderWriterList(*T*).Item Property 
 

\[Missing <summary> documentation for "P:DOL.GS.ReaderWriterList`1.Item(System.Int32)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public T this[
	int index
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	index As Integer
) As T
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property T default[int index] {
	T get (int index) sealed;
	void set (int index, T value) sealed;
}
```

**F#**<br />
``` F#
abstract Item : 'T with get, set
override Item : 'T with get, set
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: System.Int32<br /></dd></dl>

#### Property Value
Type: <a href="T_DOL_GS_ReaderWriterList_1">*T*</a>

#### Implements
IList(T).Item(Int32)<br />

## See Also


#### Reference
<a href="T_DOL_GS_ReaderWriterList_1">ReaderWriterList(T) Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />