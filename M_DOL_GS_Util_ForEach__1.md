# Util.ForEach(*T*) Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Util.ForEach``1(System.Collections.Generic.IEnumerable{``0},System.Action{``0})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static void ForEach<T>(
	this IEnumerable<T> array,
	Action<T> action
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub ForEach(Of T) ( 
	array As IEnumerable(Of T),
	action As Action(Of T)
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
static void ForEach(
	IEnumerable<T>^ array, 
	Action<T>^ action
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ForEach : 
        array : IEnumerable<'T> * 
        action : Action<'T> -> unit 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: System.Collections.Generic.IEnumerable(*T*)<br />\[Missing <param name="array"/> documentation for "M:DOL.GS.Util.ForEach``1(System.Collections.Generic.IEnumerable{``0},System.Action{``0})"\]</dd><dt>action</dt><dd>Type: System.Action(*T*)<br />\[Missing <param name="action"/> documentation for "M:DOL.GS.Util.ForEach``1(System.Collections.Generic.IEnumerable{``0},System.Action{``0})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:DOL.GS.Util.ForEach``1(System.Collections.Generic.IEnumerable{``0},System.Action{``0})"\]</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type IEnumerable(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_Util">Util Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />