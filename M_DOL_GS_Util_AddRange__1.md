# Util.AddRange(*T*) Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Util.AddRange``1(System.Collections.Generic.IList{``0},System.Collections.Generic.IList{``0})"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static void AddRange<T>(
	this IList<T> list,
	IList<T> addList
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub AddRange(Of T) ( 
	list As IList(Of T),
	addList As IList(Of T)
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
static void AddRange(
	IList<T>^ list, 
	IList<T>^ addList
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member AddRange : 
        list : IList<'T> * 
        addList : IList<'T> -> unit 

```


#### Parameters
&nbsp;<dl><dt>list</dt><dd>Type: System.Collections.Generic.IList(*T*)<br />\[Missing <param name="list"/> documentation for "M:DOL.GS.Util.AddRange``1(System.Collections.Generic.IList{``0},System.Collections.Generic.IList{``0})"\]</dd><dt>addList</dt><dd>Type: System.Collections.Generic.IList(*T*)<br />\[Missing <param name="addList"/> documentation for "M:DOL.GS.Util.AddRange``1(System.Collections.Generic.IList{``0},System.Collections.Generic.IList{``0})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:DOL.GS.Util.AddRange``1(System.Collections.Generic.IList{``0},System.Collections.Generic.IList{``0})"\]</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type IList(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_Util">Util Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />