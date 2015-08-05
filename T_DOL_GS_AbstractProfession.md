# AbstractProfession Class
 

\[Missing <summary> documentation for "T:DOL.GS.AbstractProfession"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_AbstractCraftingSkill">DOL.GS.AbstractCraftingSkill</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.AbstractProfession<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy" />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public abstract class AbstractProfession : AbstractCraftingSkill
```

**VB**<br />
``` VB
Public MustInherit Class AbstractProfession
	Inherits AbstractCraftingSkill
```

**C++**<br />
``` C++
public ref class AbstractProfession abstract : public AbstractCraftingSkill
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type AbstractProfession =  
    class
        inherit AbstractCraftingSkill
    end
```

The AbstractProfession type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractProfession__ctor">AbstractProfession</a></td><td>
Initializes a new instance of the AbstractProfession class</td></tr></table>&nbsp;
<a href="#abstractprofession-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractCraftingSkill_CRAFTER_TITLE_PREFIX">CRAFTER_TITLE_PREFIX</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractCraftingSkill_eSkill">eSkill</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractCraftingSkill_Icon">Icon</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractCraftingSkill_Name">Name</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_DOL_GS_AbstractProfession_Profession">Profession</a></td><td /></tr></table>&nbsp;
<a href="#abstractprofession-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_BuildCraftedItem">BuildCraftedItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CalculateChanceToGainPoint">CalculateChanceToGainPoint</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CalculateChanceToMakeItem">CalculateChanceToMakeItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CanPlayerStartToCraftItem">CanPlayerStartToCraftItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CheckForTools">CheckForTools</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CheckRawMaterials">CheckRawMaterials</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CheckSecondCraftingSkillRequirement">CheckSecondCraftingSkillRequirement</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CraftItem">CraftItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GainCraftingSkillPoints">GainCraftingSkillPoints</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GetCraftingTime">GetCraftingTime</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GetItemCon">GetItemCon</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GetQuality">GetQuality</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GetSecondaryCraftingSkillMinimumLevel">GetSecondaryCraftingSkillMinimumLevel</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractProfession_GetTitle">GetTitle</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_DOL_GS_AbstractProfession_GetTitleFormat">GetTitleFormat</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_MakeItem">MakeItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_RemoveUsedMaterials">RemoveUsedMaterials</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_StartCraftingTimerAndSetCallBackMethod">StartCraftingTimerAndSetCallBackMethod</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_StopCraftingCurrentItem">StopCraftingCurrentItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#abstractprofession-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />

## Inheritance HierarchySystem.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_AbstractCraftingSkill">DOL.GS.AbstractCraftingSkill</a><br />&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.AbstractProfession<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_AdvancedCraftingSkill">DOL.GS.AdvancedCraftingSkill</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_ArmorCrafting">DOL.GS.ArmorCrafting</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_BasicCrafting">DOL.GS.BasicCrafting</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Fletching">DOL.GS.Fletching</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SiegeCrafting">DOL.GS.SiegeCrafting</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Tailoring">DOL.GS.Tailoring</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_WeaponCrafting">DOL.GS.WeaponCrafting</a><br />