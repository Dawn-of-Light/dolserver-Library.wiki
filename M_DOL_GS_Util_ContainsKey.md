# Util.ContainsKey Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Util.ContainsKey(System.String,System.String,System.String[])"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static IList<string> ContainsKey(
	this string str,
	string startKey,
	params string[] args
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ContainsKey ( 
	str As String,
	startKey As String,
	ParamArray args As String()
) As IList(Of String)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static IList<String^>^ ContainsKey(
	String^ str, 
	String^ startKey, 
	... array<String^>^ args
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ContainsKey : 
        str : string * 
        startKey : string * 
        args : string[] -> IList<string> 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: System.String<br />\[Missing <param name="str"/> documentation for "M:DOL.GS.Util.ContainsKey(System.String,System.String,System.String[])"\]</dd><dt>startKey</dt><dd>Type: System.String<br />\[Missing <param name="startKey"/> documentation for "M:DOL.GS.Util.ContainsKey(System.String,System.String,System.String[])"\]</dd><dt>args</dt><dd>Type: System.String[]<br />\[Missing <param name="args"/> documentation for "M:DOL.GS.Util.ContainsKey(System.String,System.String,System.String[])"\]</dd></dl>

#### Return Value
Type: IList(String)<br />\[Missing <returns> documentation for "M:DOL.GS.Util.ContainsKey(System.String,System.String,System.String[])"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type String. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_Util">Util Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />