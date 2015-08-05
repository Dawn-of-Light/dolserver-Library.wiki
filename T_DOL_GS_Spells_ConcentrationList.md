# ConcentrationList Class
 

\[Missing <summary> documentation for "T:DOL.GS.Spells.ConcentrationList"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.Spells.ConcentrationList<br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Spells">DOL.GS.Spells</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class ConcentrationList : IEnumerable<IConcentrationEffect>, 
	IEnumerable
```

**VB**<br />
``` VB
Public Class ConcentrationList
	Implements IEnumerable(Of IConcentrationEffect), IEnumerable
```

**C++**<br />
``` C++
public ref class ConcentrationList : IEnumerable<IConcentrationEffect^>, 
	IEnumerable
```

**F#**<br />
``` F#
type ConcentrationList =  
    class
        interface IEnumerable<IConcentrationEffect>
        interface IEnumerable
    end
```

The ConcentrationList type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Spells_ConcentrationList__cctor">ConcentrationList</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ConcentrationList__ctor">ConcentrationList</a></td><td>
Initializes a new instance of the ConcentrationList class</td></tr></table>&nbsp;
<a href="#concentrationlist-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ConcentrationList_ConcSpellsCount">ConcSpellsCount</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ConcentrationList_Count">Count</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ConcentrationList_Item">Item</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Spells_ConcentrationList_UsedConcentration">UsedConcentration</a></td><td /></tr></table>&nbsp;
<a href="#concentrationlist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ConcentrationList_Add">Add</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ConcentrationList_BeginChanges">BeginChanges</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ConcentrationList_CancelAll">CancelAll()</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ConcentrationList_CancelAll_1">CancelAll(Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ConcentrationList_CommitChanges">CommitChanges</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ConcentrationList_GetAllOfType">GetAllOfType</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ConcentrationList_GetEnumerator">GetEnumerator</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ConcentrationList_GetOfType">GetOfType</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Spells_ConcentrationList_Remove">Remove</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#concentrationlist-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_DOL_GS_Util_ForEach__1">ForEach(IConcentrationEffect)</a></td><td> (Defined by <a href="T_DOL_GS_Util">Util</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_DOL_GS_WorldMgr_OfTypeAndToArray__1">OfTypeAndToArray(IConcentrationEffect)</a></td><td> (Defined by <a href="T_DOL_GS_WorldMgr">WorldMgr</a>.)</td></tr></table>&nbsp;
<a href="#concentrationlist-class">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Spells_ConcentrationList_System_Collections_IEnumerable_GetEnumerator">IEnumerable.GetEnumerator</a></td><td /></tr></table>&nbsp;
<a href="#concentrationlist-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Spells">DOL.GS.Spells Namespace</a><br />