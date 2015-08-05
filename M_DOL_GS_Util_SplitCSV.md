# Util.SplitCSV Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Util.SplitCSV(System.String,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static List<string> SplitCSV(
	this string str,
	bool rangeCheck = false
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function SplitCSV ( 
	str As String,
	Optional rangeCheck As Boolean = false
) As List(Of String)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static List<String^>^ SplitCSV(
	String^ str, 
	bool rangeCheck = false
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member SplitCSV : 
        str : string * 
        ?rangeCheck : bool 
(* Defaults:
        let _rangeCheck = defaultArg rangeCheck false
*)
-> List<string> 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: System.String<br />\[Missing <param name="str"/> documentation for "M:DOL.GS.Util.SplitCSV(System.String,System.Boolean)"\]</dd><dt>rangeCheck (Optional)</dt><dd>Type: System.Boolean<br />\[Missing <param name="rangeCheck"/> documentation for "M:DOL.GS.Util.SplitCSV(System.String,System.Boolean)"\]</dd></dl>

#### Return Value
Type: List(String)<br />\[Missing <returns> documentation for "M:DOL.GS.Util.SplitCSV(System.String,System.Boolean)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type String. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_Util">Util Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />