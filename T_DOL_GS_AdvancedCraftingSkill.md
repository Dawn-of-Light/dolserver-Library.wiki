# AdvancedCraftingSkill Class
 

\[Missing <summary> documentation for "T:DOL.GS.AdvancedCraftingSkill"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="T_DOL_GS_AbstractCraftingSkill">DOL.GS.AbstractCraftingSkill</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_AbstractProfession">DOL.GS.AbstractProfession</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DOL.GS.AdvancedCraftingSkill<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_Alchemy">DOL.GS.Alchemy</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_DOL_GS_SpellCrafting">DOL.GS.SpellCrafting</a><br />
**Namespace:**&nbsp;<a href="N_DOL_GS">DOL.GS</a><br />**Assembly:**&nbsp;GameServer (in GameServer.dll) Version: 1.9.7.18692

## Syntax

**C#**<br />
``` C#
public abstract class AdvancedCraftingSkill : AbstractProfession
```

**VB**<br />
``` VB
Public MustInherit Class AdvancedCraftingSkill
	Inherits AbstractProfession
```

**C++**<br />
``` C++
public ref class AdvancedCraftingSkill abstract : public AbstractProfession
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type AdvancedCraftingSkill =  
    class
        inherit AbstractProfession
    end
```

The AdvancedCraftingSkill type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AdvancedCraftingSkill__ctor">AdvancedCraftingSkill</a></td><td>
Initializes a new instance of the AdvancedCraftingSkill class</td></tr></table>&nbsp;
<a href="#advancedcraftingskill-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractCraftingSkill_CRAFTER_TITLE_PREFIX">CRAFTER_TITLE_PREFIX</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractCraftingSkill_eSkill">eSkill</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractCraftingSkill_Icon">Icon</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_DOL_GS_AbstractCraftingSkill_Name">Name</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_DOL_GS_AbstractProfession_Profession">Profession</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractProfession">AbstractProfession</a>.)</td></tr></table>&nbsp;
<a href="#advancedcraftingskill-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AdvancedCraftingSkill_ApplyMagicalEffect">ApplyMagicalEffect</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_BuildCraftedItem">BuildCraftedItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CalculateChanceToGainPoint">CalculateChanceToGainPoint</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CalculateChanceToMakeItem">CalculateChanceToMakeItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CanPlayerStartToCraftItem">CanPlayerStartToCraftItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AdvancedCraftingSkill_CheckForTools">CheckForTools</a></td><td> (Overrides <a href="M_DOL_GS_AbstractCraftingSkill_CheckForTools">AbstractCraftingSkill.CheckForTools(GamePlayer, DBCraftedItem, ItemTemplate, IList(DBCraftedXItem))</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CheckRawMaterials">CheckRawMaterials</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CheckSecondCraftingSkillRequirement">CheckSecondCraftingSkillRequirement</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AdvancedCraftingSkill_CombineItems">CombineItems</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_CraftItem">CraftItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GainCraftingSkillPoints">GainCraftingSkillPoints</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GetCraftingTime">GetCraftingTime</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GetItemCon">GetItemCon</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Private method](media/privmethod.gif "Private method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GetQuality">GetQuality</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_GetSecondaryCraftingSkillMinimumLevel">GetSecondaryCraftingSkillMinimumLevel</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractProfession_GetTitle">GetTitle</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractProfession">AbstractProfession</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AdvancedCraftingSkill_IsAllowedToCombine">IsAllowedToCombine</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_MakeItem">MakeItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_RemoveUsedMaterials">RemoveUsedMaterials</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_StartCraftingTimerAndSetCallBackMethod">StartCraftingTimerAndSetCallBackMethod</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_DOL_GS_AbstractCraftingSkill_StopCraftingCurrentItem">StopCraftingCurrentItem</a></td><td> (Inherited from <a href="T_DOL_GS_AbstractCraftingSkill">AbstractCraftingSkill</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td> (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#advancedcraftingskill-class">Back to Top</a>

## See Also


#### Reference
<a href="N_DOL_GS">DOL.GS Namespace</a><br />