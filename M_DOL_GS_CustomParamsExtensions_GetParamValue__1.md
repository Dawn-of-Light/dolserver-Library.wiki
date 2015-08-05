# CustomParamsExtensions.GetParamValue(*T*) Method 
 

\[Missing <summary> documentation for "M:DOL.GS.CustomParamsExtensions.GetParamValue``1(DOL.GS.ICustomParamsValuable,System.String)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static T GetParamValue<T>(
	this ICustomParamsValuable obj,
	string key
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetParamValue(Of T) ( 
	obj As ICustomParamsValuable,
	key As String
) As T
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
static T GetParamValue(
	ICustomParamsValuable^ obj, 
	String^ key
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetParamValue : 
        obj : ICustomParamsValuable * 
        key : string -> 'T 

```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_DOL_GS_ICustomParamsValuable">DOL.GS.ICustomParamsValuable</a><br />\[Missing <param name="obj"/> documentation for "M:DOL.GS.CustomParamsExtensions.GetParamValue``1(DOL.GS.ICustomParamsValuable,System.String)"\]</dd><dt>key</dt><dd>Type: System.String<br />\[Missing <param name="key"/> documentation for "M:DOL.GS.CustomParamsExtensions.GetParamValue``1(DOL.GS.ICustomParamsValuable,System.String)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:DOL.GS.CustomParamsExtensions.GetParamValue``1(DOL.GS.ICustomParamsValuable,System.String)"\]</dd></dl>

#### Return Value
Type: *T*<br />\[Missing <returns> documentation for "M:DOL.GS.CustomParamsExtensions.GetParamValue``1(DOL.GS.ICustomParamsValuable,System.String)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_DOL_GS_ICustomParamsValuable">ICustomParamsValuable</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_CustomParamsExtensions">CustomParamsExtensions Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />