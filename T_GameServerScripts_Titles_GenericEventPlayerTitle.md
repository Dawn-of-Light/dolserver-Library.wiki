# GenericEventPlayerTitle Class
 

\[Missing <summary> documentation for "T:GameServerScripts.Titles.GenericEventPlayerTitle"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_PlayerTitles_SimplePlayerTitle">DOL.GS.PlayerTitles.SimplePlayerTitle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_PlayerTitles_EventPlayerTitle">DOL.GS.PlayerTitles.EventPlayerTitle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GameServerScripts.Titles.GenericEventPlayerTitle<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GameServerScripts_Titles_NoGenderGenericEventPlayerTitle">GameServerScripts.Titles.NoGenderGenericEventPlayerTitle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GameServerScripts_Titles_RealmGenericEventPlayerTitle">GameServerScripts.Titles.RealmGenericEventPlayerTitle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GameServerScripts_Titles_TranslatedGenericEventPlayerTitle">GameServerScripts.Titles.TranslatedGenericEventPlayerTitle</a><br />
**Namespace:**&nbsp;<a href="N_GameServerScripts_Titles">GameServerScripts.Titles</a><br />**Assembly:**&nbsp;GameServerScripts (in GameServerScripts.dll) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public abstract class GenericEventPlayerTitle : EventPlayerTitle
```

**VB**<br />
``` VB
Public MustInherit Class GenericEventPlayerTitle
	Inherits EventPlayerTitle
```

**C++**<br />
``` C++
public ref class GenericEventPlayerTitle abstract : public EventPlayerTitle
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type GenericEventPlayerTitle =  
    class
        inherit EventPlayerTitle
    end
```

The GenericEventPlayerTitle type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GameServerScripts_Titles_GenericEventPlayerTitle__ctor">GenericEventPlayerTitle</a></td><td>
Initializes a new instance of the GenericEventPlayerTitle class</td></tr></table>&nbsp;
<a href="#genericeventplayertitle-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_PlayerTitles_EventPlayerTitle_Event">Event</a></td><td> (Inherited from <a href="T_DOL_GS_PlayerTitles_EventPlayerTitle">EventPlayerTitle</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GameServerScripts_Titles_GenericEventPlayerTitle_GenericNames">GenericNames</a></td><td /></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GameServerScripts_Titles_GenericEventPlayerTitle_SuitableMethod">SuitableMethod</a></td><td /></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GameServerScripts_Titles_GenericEventPlayerTitle_Translate">Translate</a></td><td /></tr></table>&nbsp;
<a href="#genericeventplayertitle-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_PlayerTitles_EventPlayerTitle_EventCallback">EventCallback</a></td><td> (Inherited from <a href="T_DOL_GS_PlayerTitles_EventPlayerTitle">EventPlayerTitle</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GameServerScripts_Titles_GenericEventPlayerTitle_GetDescription">GetDescription</a></td><td> (Overrides <a href="M_DOL_GS_PlayerTitles_SimplePlayerTitle_GetDescription">SimplePlayerTitle.GetDescription(GamePlayer)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GameServerScripts_Titles_GenericEventPlayerTitle_GetValue">GetValue</a></td><td> (Overrides <a href="M_DOL_GS_PlayerTitles_SimplePlayerTitle_GetValue">SimplePlayerTitle.GetValue(GamePlayer, GamePlayer)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PlayerTitles_SimplePlayerTitle_IsForced">IsForced</a></td><td> (Inherited from <a href="T_DOL_GS_PlayerTitles_SimplePlayerTitle">SimplePlayerTitle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GameServerScripts_Titles_GenericEventPlayerTitle_IsSuitable">IsSuitable</a></td><td> (Overrides <a href="M_DOL_GS_PlayerTitles_SimplePlayerTitle_IsSuitable">SimplePlayerTitle.IsSuitable(GamePlayer)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PlayerTitles_SimplePlayerTitle_OnTitleGained">OnTitleGained</a></td><td> (Inherited from <a href="T_DOL_GS_PlayerTitles_SimplePlayerTitle">SimplePlayerTitle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PlayerTitles_SimplePlayerTitle_OnTitleLost">OnTitleLost</a></td><td> (Inherited from <a href="T_DOL_GS_PlayerTitles_SimplePlayerTitle">SimplePlayerTitle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_GameServerScripts_Titles_GenericEventPlayerTitle_TryTranslate">TryTranslate</a></td><td /></tr></table>&nbsp;
<a href="#genericeventplayertitle-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GameServerScripts_Titles">GameServerScripts.Titles Namespace</a><br />