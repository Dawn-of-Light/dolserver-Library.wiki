# CustomParamsExtensions.GetParamValues(*K*, *V*) Method (ICustomParamsValuable, String)
 

\[Missing <summary> documentation for "M:DOL.GS.CustomParamsExtensions.GetParamValues``2(DOL.GS.ICustomParamsValuable,System.String)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public static IDictionary<K, V> GetParamValues<K, V>(
	this ICustomParamsValuable obj,
	string key
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetParamValues(Of K, V) ( 
	obj As ICustomParamsValuable,
	key As String
) As IDictionary(Of K, V)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename K, typename V>
static IDictionary<K, V>^ GetParamValues(
	ICustomParamsValuable^ obj, 
	String^ key
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetParamValues : 
        obj : ICustomParamsValuable * 
        key : string -> IDictionary<'K, 'V> 

```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_DOL_GS_ICustomParamsValuable">DOL.GS.ICustomParamsValuable</a><br />\[Missing <param name="obj"/> documentation for "M:DOL.GS.CustomParamsExtensions.GetParamValues``2(DOL.GS.ICustomParamsValuable,System.String)"\]</dd><dt>key</dt><dd>Type: System.String<br />\[Missing <param name="key"/> documentation for "M:DOL.GS.CustomParamsExtensions.GetParamValues``2(DOL.GS.ICustomParamsValuable,System.String)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>K</dt><dd>\[Missing <typeparam name="K"/> documentation for "M:DOL.GS.CustomParamsExtensions.GetParamValues``2(DOL.GS.ICustomParamsValuable,System.String)"\]</dd><dt>V</dt><dd>\[Missing <typeparam name="V"/> documentation for "M:DOL.GS.CustomParamsExtensions.GetParamValues``2(DOL.GS.ICustomParamsValuable,System.String)"\]</dd></dl>

#### Return Value
Type: IDictionary(*K*, *V*)<br />\[Missing <returns> documentation for "M:DOL.GS.CustomParamsExtensions.GetParamValues``2(DOL.GS.ICustomParamsValuable,System.String)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_DOL_GS_ICustomParamsValuable">ICustomParamsValuable</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_DOL_GS_CustomParamsExtensions">CustomParamsExtensions Class</a><br /><a href="Overload_DOL_GS_CustomParamsExtensions_GetParamValues">GetParamValues Overload</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />