# ReaderWriterDictionary(*TKey*, *TValue*) Class
 

\[Missing <summary> documentation for "T:DOL.GS.ReaderWriterDictionary`2"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.ReaderWriterDictionary(TKey, TValue)<br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class ReaderWriterDictionary<TKey, TValue> : IDictionary<TKey, TValue>, 
	ICollection<KeyValuePair<TKey, TValue>>, IEnumerable<KeyValuePair<TKey, TValue>>, 
	IEnumerable

```

**VB**<br />
``` VB
Public Class ReaderWriterDictionary(Of TKey, TValue)
	Implements IDictionary(Of TKey, TValue), ICollection(Of KeyValuePair(Of TKey, TValue)), 
	IEnumerable(Of KeyValuePair(Of TKey, TValue)), IEnumerable
```

**C++**<br />
``` C++
generic<typename TKey, typename TValue>
public ref class ReaderWriterDictionary : IDictionary<TKey, TValue>, 
	ICollection<KeyValuePair<TKey, TValue>>, IEnumerable<KeyValuePair<TKey, TValue>>, 
	IEnumerable
```

**F#**<br />
``` F#
type ReaderWriterDictionary<'TKey, 'TValue> =  
    class
        interface IDictionary<'TKey, 'TValue>
        interface ICollection<KeyValuePair<'TKey, 'TValue>>
        interface IEnumerable<KeyValuePair<'TKey, 'TValue>>
        interface IEnumerable
    end
```


#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>\[Missing <typeparam name="TKey"/> documentation for "T:DOL.GS.ReaderWriterDictionary`2"\]</dd><dt>TValue</dt><dd>\[Missing <typeparam name="TValue"/> documentation for "T:DOL.GS.ReaderWriterDictionary`2"\]</dd></dl>&nbsp;
The ReaderWriterDictionary(TKey, TValue) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2__ctor">ReaderWriterDictionary(TKey, TValue)()</a></td><td>
Initializes a new instance of the ReaderWriterDictionary(TKey, TValue) class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2__ctor_1">ReaderWriterDictionary(TKey, TValue)(IDictionary(TKey, TValue))</a></td><td>
Initializes a new instance of the ReaderWriterDictionary(TKey, TValue) class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2__ctor_2">ReaderWriterDictionary(TKey, TValue)(Int32)</a></td><td>
Initializes a new instance of the ReaderWriterDictionary(TKey, TValue) class</td></tr></table>&nbsp;
<a href="#readerwriterdictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_ReaderWriterDictionary_2_Count">Count</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_ReaderWriterDictionary_2_IsReadOnly">IsReadOnly</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_ReaderWriterDictionary_2_Item">Item</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_ReaderWriterDictionary_2_Keys">Keys</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_ReaderWriterDictionary_2_Values">Values</a></td><td /></tr></table>&nbsp;
<a href="#readerwriterdictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_Add">Add(KeyValuePair(TKey, TValue))</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_Add_1">Add(TKey, TValue)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_AddIfNotExists">AddIfNotExists</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_AddOrReplace">AddOrReplace</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_Clear">Clear</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_Contains">Contains</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_ContainsKey">ContainsKey</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_CopyTo">CopyTo</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_FreezeWhile">FreezeWhile(Action(IDictionary(TKey, TValue)))</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_FreezeWhile__1">FreezeWhile(N)(Func(IDictionary(TKey, TValue), N))</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_GetEnumerator">GetEnumerator</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_Remove">Remove(KeyValuePair(TKey, TValue))</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_Remove_1">Remove(TKey)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_TryGetValue">TryGetValue</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_TryRemove">TryRemove</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_UpdateIfExists">UpdateIfExists</a></td><td /></tr></table>&nbsp;
<a href="#readerwriterdictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_DOL_GS_Util_ForEach__1">ForEach(KeyValuePair(TKey, TValue))</a></td><td> (Defined by <a href="T_DOL_GS_Util">Util</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_DOL_GS_WorldMgr_OfTypeAndToArray__1">OfTypeAndToArray(KeyValuePair(TKey, TValue))</a></td><td> (Defined by <a href="T_DOL_GS_WorldMgr">WorldMgr</a>.)</td></tr></table>&nbsp;
<a href="#readerwriterdictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_ReaderWriterDictionary_2_System_Collections_IEnumerable_GetEnumerator">IEnumerable.GetEnumerator</a></td><td /></tr></table>&nbsp;
<a href="#readerwriterdictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />