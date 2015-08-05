# ReaderWriterList(*T*) Class
 

\[Missing <summary> documentation for "T:DOL.GS.ReaderWriterList`1"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.ReaderWriterList(T)<br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class ReaderWriterList<T> : IList<T>, 
	ICollection<T>, IEnumerable<T>, IEnumerable

```

**VB**<br />
``` VB
Public Class ReaderWriterList(Of T)
	Implements IList(Of T), ICollection(Of T), 
	IEnumerable(Of T), IEnumerable
```

**C++**<br />
``` C++
generic<typename T>
public ref class ReaderWriterList : IList<T>, 
	ICollection<T>, IEnumerable<T>, IEnumerable
```

**F#**<br />
``` F#
type ReaderWriterList<'T> =  
    class
        interface IList<'T>
        interface ICollection<'T>
        interface IEnumerable<'T>
        interface IEnumerable
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:DOL.GS.ReaderWriterList`1"\]</dd></dl>&nbsp;
The ReaderWriterList(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1__ctor">ReaderWriterList(T)()</a></td><td>
Initializes a new instance of the ReaderWriterList(T) class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1__ctor_1">ReaderWriterList(T)(ICollection(T))</a></td><td>
Initializes a new instance of the ReaderWriterList(T) class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1__ctor_2">ReaderWriterList(T)(Int32)</a></td><td>
Initializes a new instance of the ReaderWriterList(T) class</td></tr></table>&nbsp;
<a href="#readerwriterlist(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_ReaderWriterList_1_Count">Count</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_ReaderWriterList_1_IsReadOnly">IsReadOnly</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_ReaderWriterList_1_Item">Item</a></td><td /></tr></table>&nbsp;
<a href="#readerwriterlist(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_Add">Add</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_AddIfNotExists">AddIfNotExists</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_AddOrReplace">AddOrReplace</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_Clear">Clear</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_Contains">Contains</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_CopyTo">CopyTo</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_FindIndex">FindIndex</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_FreezeWhile">FreezeWhile(Action(List(T)))</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_FreezeWhile__1">FreezeWhile(N)(Func(List(T), N))</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_GetEnumerator">GetEnumerator</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_IndexOf">IndexOf</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_Insert">Insert</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_Remove">Remove</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_RemoveAt">RemoveAt</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_TryInsert">TryInsert</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_TryRemove">TryRemove</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_TryRemoveAt">TryRemoveAt</a></td><td /></tr></table>&nbsp;
<a href="#readerwriterlist(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_DOL_GS_Util_AddRange__1">AddRange(T)</a></td><td> (Defined by <a href="T_DOL_GS_Util">Util</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_DOL_GS_Util_ForEach__1">ForEach(T)</a></td><td> (Defined by <a href="T_DOL_GS_Util">Util</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_DOL_GS_WorldMgr_OfTypeAndToArray__1">OfTypeAndToArray(T)</a></td><td> (Defined by <a href="T_DOL_GS_WorldMgr">WorldMgr</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_DOL_GS_Util_Shuffle__1">Shuffle(T)</a></td><td> (Defined by <a href="T_DOL_GS_Util">Util</a>.)</td></tr></table>&nbsp;
<a href="#readerwriterlist(*t*)-class">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_ReaderWriterList_1_System_Collections_IEnumerable_GetEnumerator">IEnumerable.GetEnumerator</a></td><td /></tr></table>&nbsp;
<a href="#readerwriterlist(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />