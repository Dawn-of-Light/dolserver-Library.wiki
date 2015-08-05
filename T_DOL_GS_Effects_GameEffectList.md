# GameEffectList Class
 

\[Missing <summary> documentation for "T:DOL.GS.Effects.GameEffectList"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;DOL.GS.Effects.GameEffectList<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Effects_GameEffectPlayerList">DOL.GS.Effects.GameEffectPlayerList</a><br />
**Namespace:**&nbsp;<a href="N_DOL_GS_Effects">DOL.GS.Effects</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class GameEffectList : IEnumerable<IGameEffect>, 
	IEnumerable
```

**VB**<br />
``` VB
Public Class GameEffectList
	Implements IEnumerable(Of IGameEffect), IEnumerable
```

**C++**<br />
``` C++
public ref class GameEffectList : IEnumerable<IGameEffect^>, 
	IEnumerable
```

**F#**<br />
``` F#
type GameEffectList =  
    class
        interface IEnumerable<IGameEffect>
        interface IEnumerable
    end
```

The GameEffectList type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Private method](media/privmethod.gif "Private method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_Effects_GameEffectList__cctor">GameEffectList</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList__ctor">GameEffectList</a></td><td>
Initializes a new instance of the GameEffectList class</td></tr></table>&nbsp;
<a href="#gameeffectlist-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_Effects_GameEffectList_Count">Count</a></td><td /></tr></table>&nbsp;
<a href="#gameeffectlist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_Add">Add</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_BeginChanges">BeginChanges</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_CancelAll">CancelAll</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_CommitChanges">CommitChanges</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_CountOfType">CountOfType(Type[])</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_CountOfType__1">CountOfType(T)()</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_GetAllOfType">GetAllOfType(Type)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_GetAllOfType__1">GetAllOfType(T)()</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_GetEnumerator">GetEnumerator</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_GetOfType">GetOfType(Type)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_GetOfType__1">GetOfType(T)()</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_OnEffectsChanged">OnEffectsChanged</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_Remove">Remove</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_RestoreAllEffects">RestoreAllEffects</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_SaveAllEffects">SaveAllEffects</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_UpdateChangedEffects">UpdateChangedEffects</a></td><td /></tr></table>&nbsp;
<a href="#gameeffectlist-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameEffectList_m_changesCount">m_changesCount</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameEffectList_m_effects">m_effects</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameEffectList_m_owner">m_owner</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_DOL_GS_Effects_GameEffectList_m_runningID">m_runningID</a></td><td /></tr></table>&nbsp;
<a href="#gameeffectlist-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_DOL_GS_Util_ForEach__1">ForEach(IGameEffect)</a></td><td> (Defined by <a href="T_DOL_GS_Util">Util</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_DOL_GS_WorldMgr_OfTypeAndToArray__1">OfTypeAndToArray(IGameEffect)</a></td><td> (Defined by <a href="T_DOL_GS_WorldMgr">WorldMgr</a>.)</td></tr></table>&nbsp;
<a href="#gameeffectlist-class">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_Effects_GameEffectList_System_Collections_IEnumerable_GetEnumerator">IEnumerable.GetEnumerator</a></td><td /></tr></table>&nbsp;
<a href="#gameeffectlist-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS_Effects">DOL.GS.Effects Namespace</a><br />