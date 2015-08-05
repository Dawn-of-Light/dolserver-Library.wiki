# WorldMgr.OfTypeAndToArray(*T*) Method 
 

\[Missing <summary> documentation for "M:DOL.GS.WorldMgr.OfTypeAndToArray``1(System.Collections.Generic.IEnumerable{``0},System.Type)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static Object[] OfTypeAndToArray<T>(
	this IEnumerable<T> input,
	Type type
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function OfTypeAndToArray(Of T) ( 
	input As IEnumerable(Of T),
	type As Type
) As Object()
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
static array<Object^>^ OfTypeAndToArray(
	IEnumerable<T>^ input, 
	Type^ type
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member OfTypeAndToArray : 
        input : IEnumerable<'T> * 
        type : Type -> Object[] 

```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: System.Collections.Generic.IEnumerable(*T*)<br />\[Missing <param name="input"/> documentation for "M:DOL.GS.WorldMgr.OfTypeAndToArray``1(System.Collections.Generic.IEnumerable{``0},System.Type)"\]</dd><dt>type</dt><dd>Type: System.Type<br />\[Missing <param name="type"/> documentation for "M:DOL.GS.WorldMgr.OfTypeAndToArray``1(System.Collections.Generic.IEnumerable{``0},System.Type)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:DOL.GS.WorldMgr.OfTypeAndToArray``1(System.Collections.Generic.IEnumerable{``0},System.Type)"\]</dd></dl>

#### Return Value
Type: Object[]<br />\[Missing <returns> documentation for "M:DOL.GS.WorldMgr.OfTypeAndToArray``1(System.Collections.Generic.IEnumerable{``0},System.Type)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type IEnumerable(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_WorldMgr">WorldMgr Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />