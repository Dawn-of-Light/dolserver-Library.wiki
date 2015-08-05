# WeaponCrafting Class
 

\[Missing <summary> documentation for "T:DOL.GS.WeaponCrafting"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_AbstractCraftingSkill">DOL.GS.AbstractCraftingSkill</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_AbstractProfession">DOL.GS.AbstractProfession</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.WeaponCrafting<br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public class WeaponCrafting : AbstractProfession
```

**VB**<br />
``` VB
Public Class WeaponCrafting
	Inherits AbstractProfession
```

**C++**<br />
``` C++
public ref class WeaponCrafting : public AbstractProfession
```

**F#**<br />
``` F#
type WeaponCrafting =  
    class
        inherit AbstractProfession
    end
```

The WeaponCrafting type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_WeaponCrafting__ctor">WeaponCrafting</a></td><td>
Initializes a new instance of the WeaponCrafting class</td></tr></table>&nbsp;
<a href="#weaponcrafting-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractCraftingSkill_CRAFTER_TITLE_PREFIX">CRAFTER_TITLE_PREFIX</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractCraftingSkill_eSkill">eSkill</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractCraftingSkill_Icon">Icon</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractCraftingSkill_Name">Name</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_DOL_GS_WeaponCrafting_Profession">Profession</a></td><td> (Overrides <a href="P_DOL_GS_AbstractProfession_Profession">AbstractProfession.Profession</a>.)</td></tr></table>&nbsp;
<a href="#weaponcrafting-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_BuildCraftedItem">BuildCraftedItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CalculateChanceToGainPoint">CalculateChanceToGainPoint</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CalculateChanceToMakeItem">CalculateChanceToMakeItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CanPlayerStartToCraftItem">CanPlayerStartToCraftItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_WeaponCrafting_CheckForTools">CheckForTools</a></td><td> (Overrides <a href="M_DOL_GS_AbstractCraftingSkill_CheckForTools">AbstractCraftingSkill.CheckForTools(GamePlayer, DBCraftedItem, ItemTemplate, IList(DBCraftedXItem))</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CheckRawMaterials">CheckRawMaterials</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CheckSecondCraftingSkillRequirement">CheckSecondCraftingSkillRequirement</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CraftItem">CraftItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_WeaponCrafting_GainCraftingSkillPoints">GainCraftingSkillPoints</a></td><td> (Overrides <a href="M_DOL_GS_AbstractCraftingSkill_GainCraftingSkillPoints">AbstractCraftingSkill.GainCraftingSkillPoints(GamePlayer, DBCraftedItem, IList(DBCraftedXItem))</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GetCraftingTime">GetCraftingTime</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GetItemCon">GetItemCon</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GetQuality">GetQuality</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_WeaponCrafting_GetSecondaryCraftingSkillMinimumLevel">GetSecondaryCraftingSkillMinimumLevel</a></td><td> (Overrides <a href="M_DOL_GS_AbstractCraftingSkill_GetSecondaryCraftingSkillMinimumLevel">AbstractCraftingSkill.GetSecondaryCraftingSkillMinimumLevel(DBCraftedItem, ItemTemplate)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractProfession_GetTitle">GetTitle</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractProfession">AbstractProfession</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_MakeItem">MakeItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_RemoveUsedMaterials">RemoveUsedMaterials</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_StartCraftingTimerAndSetCallBackMethod">StartCraftingTimerAndSetCallBackMethod</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_StopCraftingCurrentItem">StopCraftingCurrentItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#weaponcrafting-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />