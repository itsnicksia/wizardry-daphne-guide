{% set chardata = pd_read_csv('../data/adventurers.csv', dtype='str',
   index_col='Name').fillna("").loc[title] %}
 
# {{title}}  ![](../img/{{title.replace(" ","-") | lower }}-{{chardata['Primary Class'].replace(" ","-") | lower}}.jpg){align=right width="350" height=auto}  
[{{title}}'s Life Story](../life-stories/{{title.replace(" ","-")}}.md)  
{%if chardata['Personal Request'] %}[{{title}}'s Personal Request](../legendary-requests/{{title.replace(" ","-") | lower}}/{{title.replace(" ","-") | lower}}-request.md)  {% endif %}  

## Basic Info  
**Rarity**: {{ chardata['Rarity'] }}  
**Race**: {{ chardata['Race'] }}  
**Gender**: {{ chardata['Gender'] }}  
**Type**: {{ chardata['Type'] }}  
**Personality**: {{ chardata['Personality'] }}  
**Bondmate Trait**: {{ chardata['Bondmate Trait'] }}  
**Starting Class**: {{ chardata['Primary Class'] }}  
{%if chardata['Secondary Class'] %}**Class Change**: {{ chardata['Secondary Class'] }}{% endif %}  
{%if chardata['Alternate Style'] %}{%if chardata['Alternate Style2'] %}**1st** {% endif %}**Alternate Style**: {{ chardata['Alternate Style'] }}{% endif %}  
{%if chardata['Alternate Style2'] %}**2nd Alternate Style**: {{ chardata['Alternate Style2'] }}{% endif %}  

## Base Traits  

=== "Class: {{chardata['Primary Class']}}"

    <div class="nofilter-table nosort-table char-traits-table" markdown>
{{ populate_quicklist(file='adventurers.csv', return_columns=['Strength','IQ','Piety','Vitality','Dexterity','Speed','Luck'], filter_column="Name",filter_values=[title]) | convert_to_md_table | add_indentation(spaces=4) }}  
    </div>

{% if chardata['Secondary Class'] %}
=== "Class: {{chardata['Secondary Class']}}"
        
    <div class="nofilter-table nosort-table char-traits-table" markdown>
{{ populate_quicklist(file='adventurers.csv', return_columns=['Strength2','IQ2','Piety2','Vitality2','Dexterity2','Speed2','Luck2'], filter_column="Name",filter_values=[title]).set_axis(['Strength','IQ','Piety','Vitality','Dexterity','Speed','Luck'], axis=1) | convert_to_md_table | add_indentation(spaces=4) }}  
    </div> {% endif %}

{% if chardata['StrengthAlt1'] %}

=== "{{chardata['Alternate Style']}} Class: {{chardata['Primary Class']}}"

    <div class="nofilter-table nosort-table char-traits-table" markdown>
{{ populate_quicklist(file='adventurers.csv', return_columns=['StrengthAlt1','IQAlt1','PietyAlt1','VitalityAlt1','DexterityAlt1','SpeedAlt1','LuckAlt1'], filter_column="Name",filter_values=[title]).set_axis(['Strength','IQ','Piety','Vitality','Dexterity','Speed','Luck'], axis=1) | convert_to_md_table | add_indentation(spaces=4) }}  
    </div>

{% if chardata['Secondary Class'] %}
=== "{{chardata['Alternate Style']}} Class: {{chardata['Secondary Class']}}"
        
    <div class="nofilter-table nosort-table char-traits-table" markdown>
{{ populate_quicklist(file='adventurers.csv', return_columns=['StrengthAlt1CC','IQAlt1CC','PietyAlt1CC','VitalityAlt1CC','DexterityAlt1CC','SpeedAlt1CC','LuckAlt1CC'], filter_column="Name",filter_values=[title]).set_axis(['Strength','IQ','Piety','Vitality','Dexterity','Speed','Luck'], axis=1) | convert_to_md_table | add_indentation(spaces=4) }}  
    </div> {% endif %}{% endif %}

{% if chardata['StrengthAlt2'] %}

=== "{{chardata['Alternate Style2']}} Class: {{chardata['Primary Class']}}"

    <div class="nofilter-table nosort-table char-traits-table" markdown>
{{ populate_quicklist(file='adventurers.csv', return_columns=['StrengthAlt2','IQAlt2','PietyAlt2','VitalityAlt2','DexterityAlt2','SpeedAlt2','LuckAlt2'], filter_column="Name",filter_values=[title]).set_axis(['Strength','IQ','Piety','Vitality','Dexterity','Speed','Luck'], axis=1) | convert_to_md_table | add_indentation(spaces=4) }}  
    </div>

{% if chardata['Secondary Class'] %}
=== "{{chardata['Alternate Style2']}} Class: {{chardata['Secondary Class']}}"
        
    <div class="nofilter-table nosort-table char-traits-table" markdown>
{{ populate_quicklist(file='adventurers.csv', return_columns=['StrengthAlt2CC','IQAlt2CC','PietyAlt2CC','VitalityAlt2CC','DexterityAlt2CC','SpeedAlt2CC','LuckAlt2CC'], filter_column="Name",filter_values=[title]).set_axis(['Strength','IQ','Piety','Vitality','Dexterity','Speed','Luck'], axis=1) | convert_to_md_table | add_indentation(spaces=4) }}  
    </div> {% endif %}{% endif %}
{{build_iv_table_link(title)}}  
{% if chardata['Alternate Style'] %}{{build_iv_table_link(title + " - " + chardata['Alternate Style'])}}  {% endif %}  
{% if chardata['Alternate Style2'] %}{{build_iv_table_link(title + " - " + chardata['Alternate Style2'])}}  {% endif %}  

{% block PortraitSection %}

??? info "Portraits"
    === "{{chardata['Primary Class']}}"
        ![](../img/{{title.replace(" ","-") | lower }}-{{chardata['Primary Class'].replace(" ","-") | lower}}.jpg)
{% if chardata['Secondary Class'] %}
    === "{{chardata['Secondary Class']}}"
        ![](../img/{{title.replace(" ","-") | lower }}-{{chardata['Secondary Class'].replace(" ","-") | lower}}.jpg)
{% endif %}
 
{% if chardata['Personal Request'] %}
    === "{{chardata['Primary Class']}} after Personal Request"
        ![](../img/{{title.replace(" ","-") | lower }}-{{chardata['Primary Class'].replace(" ","-") | lower}}-personal-request.jpg)
  {% if chardata['Secondary Class'] %}
    === "{{chardata['Secondary Class']}} after Personal Request"
        ![](../img/{{title.replace(" ","-") | lower }}-{{chardata['Secondary Class'].replace(" ","-") | lower}}-personal-request.jpg)
  {% endif %}
{% endif %}

{% if chardata['Alternate Style'] %}
    === "{{chardata['Alternate Style']}}"
        ![](../img/{{title.replace(" ","-") | lower }}-{{chardata['Alternate Style'].replace(" ","-") | lower}}.jpg)
{% endif %}

{% if chardata['Alternate Style2'] %}
    === "{{chardata['Alternate Style2']}}"
        ![](../img/{{title.replace(" ","-") | lower }}-{{chardata['Alternate Style2'].replace(" ","-") | lower}}.jpg)
{% endif %}

{% if chardata['Personal Request'] or chardata['Alternate Style'] %}
    !!! note "Style Switching: After {% if chardata['Personal Request'] %} completing {{title}}'s Personal Request{% endif %} {% if chardata['Personal Request'] or chardata['Alternate Style'] %} or {% endif %} {% if chardata['Alternate Style'] %} merging {{title}}'s Alternate Style{% endif %}, you can freely change between style appearances by taking the character into the Training Room and triple-clicking on their portrait. This only changes appearance, skills stay as per the chosen style."
{% endif %}

{% endblock PortraitSection %}

## Skills

{% if chardata['Alternate Style'] %}
!!! note "Merging: If standard {{title}} and {{chardata['Alternate Style']}} {% if chardata['Alternate Style2'] %} or {{chardata['Alternate Style2']}}{% endif %} {{title}} are merged, inheritable skills are shared by all styles, but changing styles will swap any style-specific uninheritable and discipline skills. [See Merging Guide](/mechanics/merging.md)."
{% endif %}

!!! info "Inheritable Skill"
    === "{{chardata['Inheritable Skill']}} {% if chardata['Alternate Inheritable Skill'] %}(Standard){% endif %}"
        {{ get_skill_description(chardata['Inheritable Skill']) }}
        {% block InheritFreetext %}
        {% endblock InheritFreetext %}
    
 {% if chardata['Alternate Inheritable Skill'] %}
    === "{{chardata['Alternate Inheritable Skill']}} ({{chardata['Alternate Style']}})"
        {{ get_skill_description(chardata['Alternate Inheritable Skill']) }}
        {% block AltInheritFreetext %}
        {% endblock AltInheritFreetext %}
 {% endif %}

 {% if chardata['Alternate Inheritable Skill2'] %}
    === "{{chardata['Alternate Inheritable Skill2']}} ({{chardata['Alternate Style2']}})"
        {{ get_skill_description(chardata['Alternate Inheritable Skill2']) }}
        {% block AltInheritFreetext2 %}
        {% endblock AltInheritFreetext2 %}
 {% endif %}
 
{% if chardata['Potential Inherit'] %}
!!! info "Potential Inherit"
    === "{{chardata['Potential Inherit']}}"
        {{ get_skill_description(chardata['Potential Inherit']) }}
        {% block PotentialInheritFreetext %}
        {% endblock PotentialInheritFreetext %}
{% endif %}
       
!!! info "Unique Skill (Not Inheritable)"

    === "{{chardata['Unique Skill (Not Inheritable)']}} {% if chardata['Alternate Unique Skill (Not Inheritable)'] %}(Standard){% endif %}"
        {{ get_skill_description(chardata['Unique Skill (Not Inheritable)']) }}
        {% block UniqueSkillFreetext %}
        {% endblock UniqueSkillFreetext %}

 {% if chardata['Alternate Unique Skill (Not Inheritable)'] %}
    === "{{chardata['Alternate Unique Skill (Not Inheritable)']}} ({{chardata['Alternate Style']}})"
        {{ get_skill_description(chardata['Alternate Unique Skill (Not Inheritable)']) }}
        {% block AltUniqueSkillFreetext %}
        {% endblock AltUniqueSkillFreetext %}
 {% endif %}

 {% if chardata['Alternate Unique Skill (Not Inheritable)2'] %}
    === "{{chardata['Alternate Unique Skill (Not Inheritable)2']}} ({{chardata['Alternate Style2']}})"
        {{ get_skill_description(chardata['Alternate Unique Skill (Not Inheritable)2']) }}
        {% block AltUniqueSkillFreetext2 %}
        {% endblock AltUniqueSkillFreetext2 %}
 {% endif %}
 
!!! info "Discipline Skill"
    === "{{chardata['Discipline']}} {% if chardata['Alternate Discipline'] %}(Standard){% endif %}"
        {{ get_skill_description(chardata['Discipline']) }}
        {% block DisciplineFreetext %}
        {% endblock DisciplineFreetext %}

{% if chardata['Alternate Discipline'] %}
    === "{{chardata['Alternate Discipline']}} ({{chardata['Alternate Style']}})"
        {{ get_skill_description(chardata['Alternate Discipline']) }}
        {% block AltDisciplineFreetext %}
        {% endblock AltDisciplineFreetext %}
{% endif %}

{% if chardata['Alternate Discipline2'] %}
    === "{{chardata['Alternate Discipline2']}} ({{chardata['Alternate Style2']}})"
        {{ get_skill_description(chardata['Alternate Discipline2']) }}
        {% block AltDisciplineFreetext2 %}
        {% endblock AltDisciplineFreetext2 %}
{% endif %}

??? info "Class-learned Skills List"
    === "Class: {{chardata['Primary Class']}}"
{% if chardata['Primary Class'] in 
 ["Samurai of the Black Rod", "Mage of the Black Rod",
  "Tall Mage", "Silver-Haired Nun",
  "Dark Knight of Bastok","Abhorrent One of Tavnazia","Priestess of the Far East"]%}
        {{ populate_quicklist(filter_values=[chardata['Primary Class']], filter_column='Class', file='unique-class-skills.csv', return_columns=['Name','Level']) | complete_unique_skills_list | sort_mixed_values(sortcol="Level") | linkify_quicklist_skillnames(page.file.src_uri)| convert_to_md_table | add_indentation(spaces=8) }} 
{% else %}
        {{ populate_quicklist(filter_values=[chardata['Primary Class']], filter_column='Class', file='skills.csv', return_columns=['Level','Name','Type','Restriction']) | mage_element_trim(chardata['Primary Class'], chardata['Type']) | sort_mixed_values(sortcol="Level") | linkify_quicklist_skillnames(page.file.src_uri) | convert_to_md_table | add_indentation(spaces=8) }}
{% endif %}

{% if chardata['Secondary Class'] %}
    === "Class: {{chardata['Secondary Class']}}" 
{% if chardata['Secondary Class'] in 
 ["Samurai of the Black Rod", "Mage of the Black Rod",
  "Tall Mage", "Silver-Haired Nun",
  "Dark Knight of Bastok","Abhorrent One of Tavnazia","Priestess of the Far East"]%}
        {{ populate_quicklist(filter_values=[chardata['Secondary Class']], filter_column='Class', file='unique-class-skills.csv', return_columns=['Name','Level']) | complete_unique_skills_list | sort_mixed_values(sortcol="Level") | linkify_quicklist_skillnames(page.file.src_uri)| convert_to_md_table | add_indentation(spaces=8) }} 
{% else %}
        {{ populate_quicklist(filter_values=[chardata['Secondary Class']], filter_column='Class', file='skills.csv', return_columns=['Level','Name','Type','Restriction']) |  mage_element_trim(chardata['Secondary Class'], chardata['Type']) | sort_mixed_values(sortcol="Level") | linkify_quicklist_skillnames(page.file.src_uri) | convert_to_md_table | add_indentation(spaces=8) }}
{% endif %}
{% endif %}  


{% block ReviewsAndAnalysis %}
{% endblock ReviewsAndAnalysis %}
