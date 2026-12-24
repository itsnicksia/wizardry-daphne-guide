---
# Just change title to character's name, should match filename, and all data
# fields will pull from adventurers.csv, skills.csv, and image folder. 

   title: Shamati

# Note image files are all lowercase, and are expected as:
# name-class.jpg, name-altform.jpg, name-class-personal-request.jpg
#
# Free text can still be added to any section in the relevant text block but
# skill text still needs to be indented 8 spaces.
#
# Reviews can be added at end be removing comments around relevant sections
# in free text block.  To not remove any block tags.  

# set debug parameter to true to save full markdown before HTML build
# in a {project_dir}/debug_output folder (if that folder exists)
   debug_render: false  

---
  
{% extends "Adventurer_parent.md" %}   
     
{% block InheritFreetext %}
{% endblock InheritFreetext %} 

{% block AltInheritFreetext %}
{% endblock AltInheritFreetext %}
     
{% block PotentialInheritFreetext %}
{% endblock PotentialInheritFreetext %}

{% block UniqueSkillFreetext %}
{% endblock UniqueSkillFreetext %}

{% block AltUniqueSkillFreetext %}
{% endblock AltUniqueSkillFreetext %}

{% block DisciplineFreetext %}
{% endblock DisciplineFreetext %}

{% block AltDisciplineFreetext %}
{% endblock AltDisciplineFreetext %}

{% block ReviewsAndAnalysis %}

## Adventurer Reviews

??? info "TheAxolotl's Analysis"
    
    Before I dive into Shamati herself, I'll touch on Monk at a very high level since that's important context for Shamati.

    Monk is our most complex melee damage dealer so far, and it's because the class is not solely a damage dealer, but a combination of strong damage and strong support. Monk revolves around building up one (or both) of two resources - Kindred Spirit on the Monk itself is the traditional self-ramp that we've seen with some adventurers. Reach certain thresholds of Spirit to unlock the ability to use very hard-hitting skills. Break is the second resource and it gets built on enemies. Once broken, some Monk skills deal increased damage and the enemy is significantly easier for the entire party to hit.

    The Monk's most damage ramp involves building Kindred Spirit to the maximum, then breaking the enemy before using Breaking Blow.

    In addition to those, Monk also has their Seal attacks, which have a chance to provide noteworthy debuffs to the enemy. Seals have a chance to apply their debuffs while simultaneously contributing to Break, but when used on a Broken enemy, the debuff is all but guaranteed to land.

    This makes Monk extremely dynamic - if you're looking for a simple Fighter replacement, look elsewhere. To perform at their best, Monks will need to be quite dynamic in their approach to a fight.

    Now, to talk about Shamati, her active skill, Meridian-Rending Shock is essentially a high-damage skill that's fueled by Break rather than by Kindred Spirit. This skill is somewhat costly SP-wise, but ramping up to full damage against a broken enemy is faster than ramping up Kindred Spirit, and just adds another damage option to the already versatile Monk kit. Keep in mind that this is not a spam skill, but given the current level 70 power levels, if you're using Shamati, she really wants this at level 3 if you want this as an option. Alternatively, you could ignore it altogether and stick with the standard Monk ramp skills, but I personally don't like losing out on that flexibility.

    Shamati's passive skill, Heavenly Eye, seems a bit weak at first glance, as it only boosts accuracy, but it can have an impact in your gearing options for Shamati. The skill itself gives a small accuracy boost across the board, but then an additional accuracy boost to attack skills. If you're already at maximum (95%) accuracy, there's no value here, but combined with the Monk's natural high accuracy growth, you can effectively ignore accuracy as a blessing on your gear. Depending on your equipment luck, this could let you slot in some additional attack power, surety, action speed, or evasion, and still reach the 95% target accuracy in a given fight.

    Shamati's Discipline, Closed-Eyed Sacred Fist is the weird one, as it increases Accuracy and Divine Power. The Accuracy increase fits with Heavenly Eye to further enable you to ignore accuracy on your blessings, however the Divine Power increase currently makes no sense. My guess is that this is a current addition for a future mechanic on Monks, but it's hard to say for sure.

    Now, the two big questions that have been asked frequently since release are how Shamati (and Monk in general) compares to Prishe, and is Shamati better than Hadmun. Regarding the former question, Monk adds more utility, while Prishe is solely damage-focused. Both have very hard-hitting ramps, but Prishe is mechanically much more straightforward. They also are fairly synergistic with each other. If you inherit Hadmun to Prishe, she can contribute to breaking, which enables Shamati (or Hadmun) to focus on Kindred Spirit and ramp up to max damage faster.

    I think the second question is a bit more nuanced. If you ask around in Discord, a majority of folks will recommend Hadmun over Shamati. I'm in the minority that prefers Shamati, but either way, you can't go wrong with either Monk. I think many people are under-valuing Meridian-Rending Shock and Heavenly Eye. Ignoring accuracy blessings has some very good potential for optimizing your stat gains. Hadmun flat out has a better Discipline, but if you're like me and don't really worry too much about that, it's a non-issue. The other advantage I think Shamati has is that Hadmun as an inherit has value to other adventurers since they can contribute to breaking. Shamati has no value as an inherit except to herself. Hadmun in general is going to be more accessible, but if you're pushing for D9 with him, it'll take you 36 copies without factoring in any copies you want to inherit elsewhere - you can eventually get there, but unless you're whaling, that won't be anytime soon. Both Monks will perform quite well and the average player most likely wouldn't see an in-battle performance difference between them.
  
## Adventurer Pull Plans

??? note "TheAxolotl's Pull Plan"

    I pulled a few Shamati's to take her to D3, and I codexed her Meridian-Rending Shock to level 3. I might take it higher in the future, but we'll see. I'm still leveling her, but I'm seeing Meridian 3 sure hitting for ~8k against non-broken enemies with only ~330 attack power, and that will only grow as I improve her gear. I think the Monk kit is excellent and might be my favorite damage dealer kit released so far.

{% endblock ReviewsAndAnalysis %}
