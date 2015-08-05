# RealmGenericEventPlayerTitle Class
 

\[Missing <summary> documentation for "T:GameServerScripts.Titles.RealmGenericEventPlayerTitle"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_PlayerTitles_SimplePlayerTitle">DOL.GS.PlayerTitles.SimplePlayerTitle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_PlayerTitles_EventPlayerTitle">DOL.GS.PlayerTitles.EventPlayerTitle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GameServerScripts_Titles_GenericEventPlayerTitle">GameServerScripts.Titles.GenericEventPlayerTitle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GameServerScripts.Titles.RealmGenericEventPlayerTitle<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GameServerScripts_Titles_AlbionRealmGenericEventPlayerTitle">GameServerScripts.Titles.AlbionRealmGenericEventPlayerTitle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GameServerScripts_Titles_HiberniaRealmGenericEventPlayerTitle">GameServerScripts.Titles.HiberniaRealmGenericEventPlayerTitle</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GameServerScripts_Titles_MidgardRealmGenericEventPlayerTitle">GameServerScripts.Titles.MidgardRealmGenericEventPlayerTitle</a><br />
**Namespace:**&nbsp;<a href="N_GameServerScripts_Titles">GameServerScripts.Titles</a><br />**Assembly:**&nbsp;GameServerScripts (in GameServerScripts.dll) Version: 1.9.7.18698

## Syntax

**C#**<br />
``` C#
public abstract class RealmGenericEventPlayerTitle : GenericEventPlayerTitle
```

**VB**<br />
``` VB
Public MustInherit Class RealmGenericEventPlayerTitle
	Inherits GenericEventPlayerTitle
```

**C++**<br />
``` C++
public ref class RealmGenericEventPlayerTitle abstract : public GenericEventPlayerTitle
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type RealmGenericEventPlayerTitle =  
    class
        inherit GenericEventPlayerTitle
    end
```

The RealmGenericEventPlayerTitle type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GameServerScripts_Titles_RealmGenericEventPlayerTitle__ctor">RealmGenericEventPlayerTitle</a></td><td>
Initializes a new instance of the RealmGenericEventPlayerTitle class</td></tr></table>&nbsp;
<a href="#realmgenericeventplayertitle-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GameServerScripts_Titles_RealmGenericEventPlayerTitle_Event">Event</a></td><td> (Overrides <a href="P_DOL_GS_PlayerTitles_EventPlayerTitle_Event">EventPlayerTitle.Event</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GameServerScripts_Titles_RealmGenericEventPlayerTitle_GenericNames">GenericNames</a></td><td> (Overrides <a href="P_GameServerScripts_Titles_GenericEventPlayerTitle_GenericNames">GenericEventPlayerTitle.GenericNames</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GameServerScripts_Titles_RealmGenericEventPlayerTitle_Realm">Realm</a></td><td /></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GameServerScripts_Titles_RealmGenericEventPlayerTitle_RRLevel">RRLevel</a></td><td /></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GameServerScripts_Titles_RealmGenericEventPlayerTitle_SuitableMethod">SuitableMethod</a></td><td> (Overrides <a href="P_GameServerScripts_Titles_GenericEventPlayerTitle_SuitableMethod">GenericEventPlayerTitle.SuitableMethod</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GameServerScripts_Titles_RealmGenericEventPlayerTitle_Translate">Translate</a></td><td> (Overrides <a href="P_GameServerScripts_Titles_GenericEventPlayerTitle_Translate">GenericEventPlayerTitle.Translate</a>.)</td></tr></table>&nbsp;
<a href="#realmgenericeventplayertitle-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_PlayerTitles_EventPlayerTitle_EventCallback">EventCallback</a></td><td> (Inherited from <a href="T_DOL_GS_PlayerTitles_EventPlayerTitle">EventPlayerTitle</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GameServerScripts_Titles_RealmGenericEventPlayerTitle_GetDescription">GetDescription</a></td><td> (Overrides <a href="M_GameServerScripts_Titles_GenericEventPlayerTitle_GetDescription">GenericEventPlayerTitle.GetDescription(GamePlayer)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GameServerScripts_Titles_GenericEventPlayerTitle_GetValue">GetValue</a></td><td> (Inherited from <a href="T_GameServerScripts_Titles_GenericEventPlayerTitle">GenericEventPlayerTitle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PlayerTitles_SimplePlayerTitle_IsForced">IsForced</a></td><td> (Inherited from <a href="T_DOL_GS_PlayerTitles_SimplePlayerTitle">SimplePlayerTitle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GameServerScripts_Titles_GenericEventPlayerTitle_IsSuitable">IsSuitable</a></td><td> (Inherited from <a href="T_GameServerScripts_Titles_GenericEventPlayerTitle">GenericEventPlayerTitle</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PlayerTitles_SimplePlayerTitle_OnTitleGained">OnTitleGained</a></td><td> (Inherited from <a href="T_DOL_GS_PlayerTitles_SimplePlayerTitle">SimplePlayerTitle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_PlayerTitles_SimplePlayerTitle_OnTitleLost">OnTitleLost</a></td><td> (Inherited from <a href="T_DOL_GS_PlayerTitles_SimplePlayerTitle">SimplePlayerTitle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#realmgenericeventplayertitle-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GameServerScripts_Titles">GameServerScripts.Titles Namespace</a><br />