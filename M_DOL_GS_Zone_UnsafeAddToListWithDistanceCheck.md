# Zone.UnsafeAddToListWithDistanceCheck Method 
 

\[Missing <summary> documentation for "M:DOL.GS.Zone.UnsafeAddToListWithDistanceCheck(DOL.GS.Zone.SubNodeElement,System.Int32,System.Int32,System.Int32,System.UInt32,System.Int32,System.Int32,System.Collections.ArrayList,DOL.GS.Collections.Hashtable,DOL.GS.Collections.Hashtable,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
private void UnsafeAddToListWithDistanceCheck(
	Zone.SubNodeElement startElement,
	int x,
	int y,
	int z,
	uint sqRadius,
	int typeIndex,
	int subZoneIndex,
	ArrayList partialList,
	Hashtable inZoneElements,
	Hashtable outOfZoneElements,
	bool ignoreZ
)
```

**VB**<br />
``` VB
Private Sub UnsafeAddToListWithDistanceCheck ( 
	startElement As Zone.SubNodeElement,
	x As Integer,
	y As Integer,
	z As Integer,
	sqRadius As UInteger,
	typeIndex As Integer,
	subZoneIndex As Integer,
	partialList As ArrayList,
	inZoneElements As Hashtable,
	outOfZoneElements As Hashtable,
	ignoreZ As Boolean
)
```

**C++**<br />
``` C++
private:
void UnsafeAddToListWithDistanceCheck(
	Zone.SubNodeElement^ startElement, 
	int x, 
	int y, 
	int z, 
	unsigned int sqRadius, 
	int typeIndex, 
	int subZoneIndex, 
	ArrayList^ partialList, 
	Hashtable^ inZoneElements, 
	Hashtable^ outOfZoneElements, 
	bool ignoreZ
)
```

**F#**<br />
``` F#
private member UnsafeAddToListWithDistanceCheck : 
        startElement : Zone.SubNodeElement * 
        x : int * 
        y : int * 
        z : int * 
        sqRadius : uint32 * 
        typeIndex : int * 
        subZoneIndex : int * 
        partialList : ArrayList * 
        inZoneElements : Hashtable * 
        outOfZoneElements : Hashtable * 
        ignoreZ : bool -> unit 

```


#### Parameters
&nbsp;<dl><dt>startElement</dt><dd>Type: <a href="T_DOL_GS_Zone_SubNodeElement">DOL.GS.Zone.SubNodeElement</a><br />\[Missing <param name="startElement"/> documentation for "M:DOL.GS.Zone.UnsafeAddToListWithDistanceCheck(DOL.GS.Zone.SubNodeElement,System.Int32,System.Int32,System.Int32,System.UInt32,System.Int32,System.Int32,System.Collections.ArrayList,DOL.GS.Collections.Hashtable,DOL.GS.Collections.Hashtable,System.Boolean)"\]</dd><dt>x</dt><dd>Type: System.Int32<br />\[Missing <param name="x"/> documentation for "M:DOL.GS.Zone.UnsafeAddToListWithDistanceCheck(DOL.GS.Zone.SubNodeElement,System.Int32,System.Int32,System.Int32,System.UInt32,System.Int32,System.Int32,System.Collections.ArrayList,DOL.GS.Collections.Hashtable,DOL.GS.Collections.Hashtable,System.Boolean)"\]</dd><dt>y</dt><dd>Type: System.Int32<br />\[Missing <param name="y"/> documentation for "M:DOL.GS.Zone.UnsafeAddToListWithDistanceCheck(DOL.GS.Zone.SubNodeElement,System.Int32,System.Int32,System.Int32,System.UInt32,System.Int32,System.Int32,System.Collections.ArrayList,DOL.GS.Collections.Hashtable,DOL.GS.Collections.Hashtable,System.Boolean)"\]</dd><dt>z</dt><dd>Type: System.Int32<br />\[Missing <param name="z"/> documentation for "M:DOL.GS.Zone.UnsafeAddToListWithDistanceCheck(DOL.GS.Zone.SubNodeElement,System.Int32,System.Int32,System.Int32,System.UInt32,System.Int32,System.Int32,System.Collections.ArrayList,DOL.GS.Collections.Hashtable,DOL.GS.Collections.Hashtable,System.Boolean)"\]</dd><dt>sqRadius</dt><dd>Type: System.UInt32<br />\[Missing <param name="sqRadius"/> documentation for "M:DOL.GS.Zone.UnsafeAddToListWithDistanceCheck(DOL.GS.Zone.SubNodeElement,System.Int32,System.Int32,System.Int32,System.UInt32,System.Int32,System.Int32,System.Collections.ArrayList,DOL.GS.Collections.Hashtable,DOL.GS.Collections.Hashtable,System.Boolean)"\]</dd><dt>typeIndex</dt><dd>Type: System.Int32<br />\[Missing <param name="typeIndex"/> documentation for "M:DOL.GS.Zone.UnsafeAddToListWithDistanceCheck(DOL.GS.Zone.SubNodeElement,System.Int32,System.Int32,System.Int32,System.UInt32,System.Int32,System.Int32,System.Collections.ArrayList,DOL.GS.Collections.Hashtable,DOL.GS.Collections.Hashtable,System.Boolean)"\]</dd><dt>subZoneIndex</dt><dd>Type: System.Int32<br />\[Missing <param name="subZoneIndex"/> documentation for "M:DOL.GS.Zone.UnsafeAddToListWithDistanceCheck(DOL.GS.Zone.SubNodeElement,System.Int32,System.Int32,System.Int32,System.UInt32,System.Int32,System.Int32,System.Collections.ArrayList,DOL.GS.Collections.Hashtable,DOL.GS.Collections.Hashtable,System.Boolean)"\]</dd><dt>partialList</dt><dd>Type: System.Collections.ArrayList<br />\[Missing <param name="partialList"/> documentation for "M:DOL.GS.Zone.UnsafeAddToListWithDistanceCheck(DOL.GS.Zone.SubNodeElement,System.Int32,System.Int32,System.Int32,System.UInt32,System.Int32,System.Int32,System.Collections.ArrayList,DOL.GS.Collections.Hashtable,DOL.GS.Collections.Hashtable,System.Boolean)"\]</dd><dt>inZoneElements</dt><dd>Type: <a href="T_DOL_GS_Collections_Hashtable">DOL.GS.Collections.Hashtable</a><br />\[Missing <param name="inZoneElements"/> documentation for "M:DOL.GS.Zone.UnsafeAddToListWithDistanceCheck(DOL.GS.Zone.SubNodeElement,System.Int32,System.Int32,System.Int32,System.UInt32,System.Int32,System.Int32,System.Collections.ArrayList,DOL.GS.Collections.Hashtable,DOL.GS.Collections.Hashtable,System.Boolean)"\]</dd><dt>outOfZoneElements</dt><dd>Type: <a href="T_DOL_GS_Collections_Hashtable">DOL.GS.Collections.Hashtable</a><br />\[Missing <param name="outOfZoneElements"/> documentation for "M:DOL.GS.Zone.UnsafeAddToListWithDistanceCheck(DOL.GS.Zone.SubNodeElement,System.Int32,System.Int32,System.Int32,System.UInt32,System.Int32,System.Int32,System.Collections.ArrayList,DOL.GS.Collections.Hashtable,DOL.GS.Collections.Hashtable,System.Boolean)"\]</dd><dt>ignoreZ</dt><dd>Type: System.Boolean<br />\[Missing <param name="ignoreZ"/> documentation for "M:DOL.GS.Zone.UnsafeAddToListWithDistanceCheck(DOL.GS.Zone.SubNodeElement,System.Int32,System.Int32,System.Int32,System.UInt32,System.Int32,System.Int32,System.Collections.ArrayList,DOL.GS.Collections.Hashtable,DOL.GS.Collections.Hashtable,System.Boolean)"\]</dd></dl>

## See Also


#### Reference
<a href="T_DOL_GS_Zone">Zone Class</a><br /><a href="N_DOL_GS">DOL.GS Namespace</a><br />