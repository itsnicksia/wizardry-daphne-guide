# Passives Skill Levels

!!! warning "Work in Progress"
    - This is a brand new page. There will be errors and missing information. 
    - Ctrl + F5 to refresh. The page is updated regularly. 
    - If you want to help: 
        - Leave a comment at the bottom of this page.
        - Post in the dedicated [Discord](https://discord.gg/CQETxvUW) Forum called Theorycrafting.

## Overview

=== "Table Guide" 

    - The numeric value in the cell is what is gained per level. The number in '(#)' is the cumulative total up to that level. 
    - A blank space means that we have no information on that entry.
    - A `-` means that nothing is gained at that level. 
    - L refers to the level of the passive. Lv4 = Level 4. 
    - Inherits with <span style="color: DarkOrange">Name P</span> refer to Potential inherits. Full list [here](../adventurers/quicklist/adventurer-quicklist.md#__tabbed_1_4).
    - Inherits with <span style="color: cyan">Name A</span> refer to inherits from an alternative style.

=== "How accurate are the numbers?"

    - Expectation Setting
        - Drecom does not publicly share any information on exact values or formulas. All data is from dedicated fans across multiple online communities and the unofficial [Discord](https://discord.gg/CQETxvUW).  
        - Even with perfect data there are going to be errors due to damage variance and RNG. Drecom uses sophisticated formulas, scaling, and weighted variables, which are difficult to parse even with advanced statistical tools. 
        - This is not a definitive, 100% accurate source and should not be viewed in that way. 
    - Confirmed 
        - Any passive that gives a flat stat gain per level. 
        - Level 1-3 on the vast majority of passives. 
    - Approximations 
        - Passives that have % values, proc chances, or scale off a Trait. We are actively working on scaling formulas to fit the collected data. 
        - Drecom tends to use consistent per level patterns across similar passive families. 
        - Some passives have no measurable change per level. Those are defaulted to +1 per level and are generally not worth further investment. 
    - Testing    
        - Most passives have at least 1-200 observations under controlled conditions. Several passives have 500-1,000 observations. 
        - Testing is not "kill 10 enemies and call it a day". The community has many dedicated fans that use their free time to collect this information to benefit everyone. 
        - A special thanks to our high-spending members (whales) that have generously used codexes to take certain skills to Level 7 for testing. 

## Class  

- Class passives that increase a stat follow the same exact progression with a total of 25 at Level 7.
- For HP, MP, and SP are the same as well with a total of 60 at Level 7.
- Class passives do not increase Traits, but derived stats.
- Additional tabs are for passives that effect multiple stats or require a more in-depth explanation.

### Fighter 

=== "Stats"

    <div class="nofilter-table nosort-table" markdown>
    
    | Passive Name &emsp; &emsp; &emsp;     | Inherit  &emsp; &emsp; &emsp; &emsp;  | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 | 
    |:----------------|:---------|----|----|----|----|----|----|----|
    | Accuracy Up     | <span style="color: DarkOrange">Chloe P</span> | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    | Attack Up       | Gaston   | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    | Defense Up      | <span style="color: cyan">Chloe A</span> | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    | HP Up           | Benjamin | 4  | 6 (10)  | 8 (18)  | 10 (28) | 12 (40)  | 14 (54) | 6 (60) |
    
    </div>

=== "Armsmanship" 

    === "1H Weapon" 

        <div class="nofilter-table nosort-table" markdown>
    
        |                   | Lv1 | Lv2    | Lv3    | Lv4     | Lv5     | Lv6     | Lv7     |
        |:------------------|-----|--------|--------|---------|---------|---------|---------|
        | Accuracy          |  7  | 1 (8)  | 1 (9)  | 1 (10)  | 1 (11)  | 1 (12)  | 1 (13)  |
        | Action Speed &emsp; &emsp; &emsp; &emsp; &emsp;       |  7  | 1 (8)  | 1 (9)  | 1 (10)  | 1 (11)  | 1 (12)  | 1 (13)  |

        </div>

        - Applies to only Dagger, Sword, Axe, Staff, Blunt, Throwing Ninja Tool, Ninjato, and Katana.
    
    === "2H Weapon" 

        <div class="nofilter-table nosort-table" markdown>
    
        |                   | Lv1 | Lv2    | Lv3     | Lv4     | Lv5     | Lv6     | Lv7     |
        |:------------------|-----|--------|---------|---------|---------|---------|---------|
        | Accuracy          |  9  | 1 (10) | 1 (11)  | 1 (12)  | 1 (13)  | 1 (14)  | 1 (15)  |
        | Attack Power &emsp; &emsp; &emsp; &emsp; &emsp;      |  9  | 1 (10) | 1 (11)  | 1 (12)  | 1 (13)  | 1 (14)  | 1 (15)  |

        </div>

        - Applies to only Sword, Spear, Axe, Staff, Blunt, Bow, and Odachi.

=== "Counterattack" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2     | Lv3     | Lv4     | Lv5     | Lv6     | Lv7     |
    |:------------------|-----|---------|---------|---------|---------|---------|---------|
    | Proc Chance       | 15  | 2 (17)  | 3 (20)  | 2 (22)  | 3 (25)  | 2 (27)  | 6 (33)  |

    </div>

    - Only procs after successfuly evading an enemy attack. Must be equipped with a close or mid-ranged weapon. 
    - Only single-target or random-target attacks can be countered.
    - Table values are the base proc chance and do not include the Luck bonus. 
    - Formula: Proc Chance % = `Base + (Luck x 0.08)`
    - Example: Lv1 with 50 Luck = 15 + 4 = 19%. 


=== "Follow-Up Attack" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2     | Lv3     | Lv4     | Lv5      | Lv6      | Lv7      |
    |:------------------|-----|---------|---------|---------|----------|----------|----------|
    | Proc Chance       | 5   | 1 (6)   | 2 (8)   | 1 (9)   | 2 (11)   | 1 (12)   | 3 (15)   |

    </div>

    - Only procs on basic attacks. Adds one extra hit to that attack.
    - +6% proc chance when a 2H weapon is equipped.
    - Table values are the base proc chance and do not include the Luck or 2H bonus.
    - Formula: Proc Chance % = `Base + (Luck x 0.08) + 6 (two-handed only)`
    - Example: Lv1 with 50 Luck and a two-handed weapon = 5 + 4 + 6 = 15%.


=== "Way of the Warrior"

    <div class="nofilter-table nosort-table" markdown>
    
    | Damage Modifier &emsp; &emsp; &emsp; &emsp;         | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 | 
    |:-------------------------|-----|-----|-----|-----|-----|-----|-----|
    | Per Level                | 8%  | 1%  | 2%  | 1%  | 3%  | 2%  | 3%  |
    | Total                    | 8%  | 9%  | 11% | 12% | 15% | 17% | 20% |
    
     </div>    
    
    - Damage modifier for basic attacks and skills. 
    - Only applies when using a short- or medium-range weapon. Does not apply to Bows or Kunais. 
    - Inherit from:
         - <span style="color: DarkOrange">Gandolfo P</span>
         - <span style="color: DarkOrange">Ophelia P</span>

=== "Will to Fight" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2    | Lv3    | Lv4    | Lv5    | Lv6    | Lv7     |
    |:------------------|-----|--------|--------|--------|--------|--------|---------|
    | Accuracy &emsp; &emsp; &emsp; &emsp; &emsp;          | 15  | 2 (17) | 3 (20) | 2 (22) | 3 (25) | 3 (28) | 7 (35)  |
    | Evasion           | 15  | 2 (17) | 3 (20) | 2 (22) | 3 (25) | 3 (28) | 7 (35)  |
    | Surety            | 15  | 2 (17) | 3 (20) | 2 (22) | 3 (25) | 3 (28) | 7 (35)  |

    </div>
    
    - Activates at or below 50% HP. The HP threshold does not change with higher skill levels. 
    - Inherited from Olive.

### Knight

=== "Stats"

    <div class="nofilter-table nosort-table" markdown>
    
    | Passive Name &emsp; &emsp; &emsp;     | Inherit  &emsp; &emsp; &emsp; &emsp;  | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 | 
    |:------------------|:---------|----|----|----|----|----|----|----|
    | Defense Up        |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    | HP Up             |          | 4  | 6 (10)  | 8 (18)  | 10 (28) | 12 (40)  | 14 (54) | 6 (60) |
    | Magic Defense Up  | <span style="color: DarkOrange">Barbara P</span> &emsp; &emsp; | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    | Resistance Up     |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    
     </div>

=== "Formula Estimate" 

    === "Data Accuracy" 

        - The Knight class has the largest number of passives that scale off of Luck.
        - The Base % and Scaling Factor values in the tables come from the game data.
        - Recovery, Unyielding Will to Fight, and Way of the Knight scale with Luck. Cover Defense and Behind Cover do not.
        - The Scaling Factor does not change at Level 4. Recovery and Way of the Knight double it at Level 7. Unyielding stays the same at all levels.

    === "Components" 
    
        - Actual % = Base % + Scaling %
        - Scaling % = (Unit's Luck x Scaling Factor) / 100
        - Use the Scaling Factor as a plain number in the formula (40% → 40).
        - The roll succeeds when Actual % is higher than a random number from 0 to 99.
        - Unyielding Will to Fight rounds the Scaling % down to a whole number. The others keep the decimal.

    === "Example - Recovery" 
    
        - Assumptions
            - Unit with 50 Luck 
            - Skill Level 4 
        - Calculation
            - Base % at Lv 4 = 26%
            - Scaling % at Lv 4 = (50 x 40) / 100 = 20%
            - Actual % = Base % + Scaling % = 26% + 20% = 46%

=== "Assault Guard" 

    <div class="nofilter-table nosort-table" markdown>

    |                    | Lv1 | Lv2    | Lv3    | Lv4    | Lv5    | Lv6    | Lv7    |
    |:-------------------|-----|--------|--------|--------|--------|--------|--------|
    | Defense            |  30 | 5 (35) | 7 (42) | 5 (47) | 6 (53) | 4 (57) | 5 (62) |
    | Defense %          | 30% | 30%    | 35%    | 35%    | 40%    | 40%    | 40%    |
    | Duration (turns) &emsp; &emsp; &emsp; &emsp; &emsp;    |   2 |      2 |      2 |      2 |      2 |      2 |      3 |

    </div> 

    - Triggers on an ambush and lasts for 2 turns with an additional turn gained at Level 7. 
    - Gives both a flat Defense bonus and a % of base Defense.
    - Inherited from Barbara. 

=== "Behind Cover" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2    | Lv3    | Lv4    | Lv5    | Lv6    | Lv7    |
    |:------------------|-----|--------|--------|--------|--------|--------|--------|
    | Proc Chance       | 20% | 3% (23%)| 2% (25%)| 3% (28%)| 2% (30%)| 2% (32%)| 3% (35%)|
    | Defense (self) &emsp; &emsp; &emsp; &emsp; &emsp;    |  -  |   -    |  10    | - (10)   | 10 (20) | - (20) | 10 (30) |

    </div>

    - As noted in the description, the proc chance is static. 
    - Defense is not added until Level 3. You gain an additional +10 DEF at Level 5 and Level 7.  
    - If building a long-term Knight, the main thresholds are at Level 3 (25% proc rate) and Level 5 (30% proc rate). Taking the skill to Level 6-7 becomes extremely expensive for only an extra 5% gain. 

=== "Cover Defense" 

    <div class="nofilter-table nosort-table" markdown>

    |                    | Lv1 | Lv2 | Lv3 | Lv4 | Lv5  | Lv6 | Lv7 |
    |--------------------|-----|-----|-----|-----|------|-----|-----|
    | Proc Value &emsp; &emsp; &emsp; &emsp; | 100 | 113 | 130 | 143 | 160  | 173 | 198 |

    </div>

    - Only works while the Knight is covering allies.
    - Proc Chance % = `Proc Value / (Number of Allies Covered)`. Guaranteed when the result is 100 or more.
    - On a proc, the Knight Guards for 1 turn and takes half damage.
    - Luck does not affect the chance.

    <div class="nofilter-table nosort-table" markdown>

    | Allies Covered &emsp; &emsp; | Lv1  | Lv4  | Lv7  |
    |:-----------------------------|------|------|------|
    | 1                            | 100% | 100% | 100% |
    | 2                            | 50%  | 72%  | 99%  |
    | 3                            | 33%  | 48%  | 66%  |
    | 5                            | 20%  | 29%  | 40%  |

    </div>

=== "Magic Guard" 

    <div class="nofilter-table nosort-table" markdown>

    |                    | Lv1 | Lv2    | Lv3    | Lv4    | Lv5    | Lv6    | Lv7    |
    |:-------------------|-----|--------|--------|--------|--------|--------|--------|
    | Magic Defense &emsp; &emsp; &emsp; &emsp;      |  10 | 2 (12) | 3 (15) | 2 (17) | 3 (20) | 2 (22) | 3 (25) |

    </div> 

    - Heavy Armor and Heavy Shield only. 
    - Effect is per piece of equipment and stacks. 

=== "Recovery"

    <div class="nofilter-table nosort-table" markdown>

    |                    | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |--------------------|-----|-----|-----|-----|-----|-----|-----|
    | Base Proc Chance % &emsp; &emsp; &emsp; | 15% | 18% | 23% | 26% | 31% | 35% | 40% |
    | Scaling Factor     | 40%  | 40%  | 40%  | 40%  | 40%  | 40% | 80% |


    </div> 

    - Proc Chance % = `Base % + ((Luck x Scaling Factor) / 100)`. The decimal is kept.
    - Example: Lv1 with 50 Luck = 15% + ((50 x 40) / 100) = 15% + 20% = 35%.
    - Example: Lv7 with 50 Luck = 40% + ((50 x 80) / 100) = 40% + 40% = 80%.

=== "Unyielding Will to Fight" 

    <div class="nofilter-table nosort-table" markdown>

    |                    | Lv1 | Lv2 | Lv3 | Lv4 | Lv5  | Lv6 | Lv7 |
    |--------------------|-----|-----|-----|-----|------|-----|-----|
    | Base Proc Chance % &emsp; &emsp; &emsp; &emsp; | 5%  | 6%  | 8%  | 9%  | 12%  | 14% | 18% |
    | Scaling Factor     | 10%  | 10%  | 10%  | 10%  | 10%  | 10% | 10% |

    </div>

    - Checked when a hit would drop HP to 0. Only works while HP is above 1.
    - Proc Chance % = `Base % + ⌊(Luck x Scaling Factor) / 100⌋`. The Luck part is rounded down.
    - Example: Lv4 with 50 Luck = 9% + ⌊(50 x 10) / 100⌋ = 9% + 5% = 14%.
    - Example: Lv4 with 47 Luck = 9% + ⌊(47 x 10) / 100⌋ = 9% + ⌊4.7⌋ = 9% + 4% = 13%.

=== "Way of the Knight" 

    === "Skill Levels"

        <div class="nofilter-table nosort-table" markdown>

        |                    | Lv1  | Lv2  | Lv3  | Lv4  | Lv5  | Lv6  | Lv7  |
        |--------------------|------|------|------|------|------|------|------|
        | Base Proc Chance % &emsp; &emsp; &emsp; | 6%   | 7%   | 9%   | 10%  | 13%  | 15%  | 20%  |
        | Scaling Factor     | 40%  | 40%  | 40%  | 40%  | 40%  | 40%  | 80%  |
        | Damage Taken       | -50% | -50% | -50% | -50% | -50% | -50% | -60% |

        </div>

    === "Details" 

        - When the Knight takes damage, there is a chance to cut it by 50% (60% at Level 7).
        - Proc Chance % = `Base % + ((Luck x Scaling Factor) / 100)`. The decimal is kept.
        - Example: Lv4 with 50 Luck = 10% + 20% = 30%.
        - Stacks with other damage reduction. Reductions of this kind add together, then Guard (from Cover Defense) halves the result again.
        - Example: Way of the Knight Lv1 (-50%) plus Guard = Knight takes 25% damage. 

### Thief

=== "Stats" 

    <div class="nofilter-table nosort-table" markdown>
    
    | Passive Name &emsp; &emsp; &emsp;     | Inherit  &emsp; &emsp; &emsp; &emsp;  | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 | 
    |:----------------------|:---------|----|----|----|----|----|----|----|
    | Action Speed Up       | <span style="color: DarkOrange">Bakesh P</span> &emsp; &emsp; &emsp;  | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25)  |
    | Detect Up             |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25)  |
    | Evade Trap Up         |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25)  |
    | Evasion Up            | <span style="color: DarkOrange">Jean P</span>    | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25)  |
    | Surety Up             | <span style="color: DarkOrange">Viviana P</span> | 2  | 2 (4)  | 4 (8)  | 4 (12) | 4 (16)  | 4 (20)  | 5 (25) |  
    
     </div>

    - For the Treasure Trap Detection Skill (Bakesh) and Treasure Trap Disarm Skill (Jean) see the dedicated section [here](#chest-opening). 

=== "Calm Mind Technique" 

    - Straight forward passive with only one level. 
    - Reduces Fortitude loss from failing a chest by 2 (normally -4 or -5). 

=== "Cunning Pursuit" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2    | Lv3   | Lv4    | Lv5    | Lv6   | Lv7    |
    |:------------------|-----|--------|-------|--------|--------|-------|--------|
    | Surety &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;            | 10  | 2 (12) | 3 (15)| 2 (17) | 3 (20) | 3 (23) | 2 (25) |

    </div>

    - Only procs if an enemy is debuffed or has a status ailment. Either one counts.

=== "Nose for Wealth" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2      | Lv3      | Lv4      | Lv5      | Lv6      | Lv7      |
    |:------------------|-----|----------|----------|----------|----------|----------|----------|
    | Proc Chance %          | 30% | 5% (35%) | 5% (40%) | 5% (45%) | 5% (50%) | 5% (55%) | 2% (57%) |
    | # of Items &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; | 1   | 1        | 1        | 1        | 1        | 1        | 2        |

    </div>

    - Only triggers if a treasure (sellable item) drops. 
    - Stacks with the "Treasures of the Abyss" event blessing. 
    - Per level gain is exactly 5% until Level 7, which is 2%. At Level 7 the number of items increases to 2. 

=== "Stealth" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2    | Lv3    | Lv4    | Lv5    | Lv6    | Lv7    |
    |:------------------|-----|--------|--------|--------|--------|--------|--------|
    | Initiative Rate &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;   |  2  | 1 (3)  | 2 (5)  | 1 (6)  | 2 (8)  | 1 (9)  | 2 (11) |
    | Dexterity Factor  |  2  | 4      | 8      | 12     | 16     | 20     | 25     |
    
    </div>

    - The passive has a DEX scaling factor, so higher DEX should raise the frequency of Initiative battles.
    - Encounter rolls are made on the server. We do not know the exact formula.

=== "Trap Disarm Master's Resolve" 

    <div class="nofilter-table nosort-table" markdown>
    
    |               | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |---------------|-----|-----|-----|-----|-----|-----|-----|
    | Proc Chance % &emsp; &emsp; &emsp; &emsp; | 20% | 25% | 30% | 35% | 40% | 45% | 50% |
    
    </div> 

    - Borderline usefulness in A3 if your primary chest opener is struggling and getting Trapophobia frequently. 
    - Chance to cure the user's Trapophobia when an ally successfully disarms a trap.
    - Flat +5% per level through Level 7. 

=== "Treasure Master" 

    - Straight forward passive with only one level. 
    - Gives +1 attempt at disarming a chest trap. 

=== "Way of the Thief" 

    <div class="nofilter-table nosort-table" markdown>

    |                          | Lv0    | Lv1  | Lv2  | Lv3  | Lv4  | Lv5  | Lv6  | Lv7  | 
    |:-------------------------|-------|------|------|------|------|------|------|------|
    | Per Level                | -     | 20%  | 4%   | 6%   | 4%   | 4%   | 4%   | 3%   |
    | Total                    | -     | 20%  | 24%  | 30%  | 34%  | 38%  | 42%  | 45%  |
    | Total with base SUR &emsp; &emsp; &emsp;   | 175%  | 195% | 199% | 205% | 209% | 213% | 217% | 220% |

    </div>

    - SUR Damage = `Damage x SUR Modifier` 
    - SUR damage modifier is 1.75x at Lv0. 

### Priest

=== "Stats" 

    <div class="nofilter-table nosort-table" markdown>
    
    | Passive Name &emsp; &emsp; &emsp;     | Inherit  &emsp; &emsp; &emsp; &emsp;  | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 | 
    |:-----------------|:---------|----|----|----|-----|-----|-----|-----|
    | Divine Power Up  |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    | Magic Defense Up |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    | Resistance Up    |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    
     </div>

=== "Priest Weapon Mastery"

    <div class="nofilter-table nosort-table" markdown>

    |                              | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |:-----------------------------|-----|-----|-----|-----|-----|-----|-----|
    | % PIE Added &emsp; &emsp; &emsp;&emsp; &emsp; &emsp;&emsp;  | 20% | 24% | 30% | 34% | 40% | 44% | 50% |

    </div>
    
    - The table shows the % of PIE added to ATK Power.
    - Formula: ATK Bonus = `⌊(PIE x % PIE Added) / 100⌋` (rounded down). There is no cap.
    - Example: Lv7 with 80 PIE = ⌊(80 x 50) / 100⌋ = +40 ATK.

=== "Sacred Blessing" 

    <div class="nofilter-table nosort-table" markdown>

    |                              | Lv1 | Lv2     | Lv3     | Lv4     | Lv5     | Lv6     | Lv7     |
    |:-----------------------------|-----|---------|---------|---------|---------|---------|---------|
    | Damage Reduction % &emsp; &emsp; &emsp;&emsp; &emsp;           | 10% | 3% (13%)| 3% (16%)| 3% (19%)| 3% (22%)| 3% (25%)| 5% (30%)|

    </div>

    - Only applies to Undead enemies. Reduces damage from all sources.
    - Must be in the Priest class for it to be active.
    
=== "Sacred Resistance" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2    | Lv3    | Lv4    | Lv5    | Lv6    | Lv7    |
    |:------------------|-----|--------|--------|--------|--------|--------|--------|
    | Divine Power &emsp; &emsp; &emsp; &emsp; &emsp;      | 30  | 5 (35) | 7 (42) | 5 (47) | 6 (53) | 4 (57) | 5 (62) |
    | Resistance        | 45  | 5 (50) | 7 (57) | 5 (62) | 6 (68) | 4 (72) | 5 (77) |

    </div>

    - Only triggers when ambushed.
    - Turn duration is 2 rounds. Higher levels do not increase the turn duration.

=== "Way of the Priest" 

    === "Skill Levels" 

        <div class="nofilter-table nosort-table" markdown>
        
        | MP Reduction % &emsp; &emsp; &emsp;            | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 | 
        |:--------------------------|-----|-----|-----|-----|-----|-----|-----|
        | Per Level                 | 10% | 4%  | 4%  | 4%  | 4%  | 4%  | 5%  |    
        | Total                     | 10% | 14% | 18% | 22% | 26% | 30% | 35% |    

        </div>

        - 10% reduction at Level 1. 
        - All subsequent levels are an additional 4%, and 5% at Level 7. 
        - Only reduces the MP cost of restoration and support spells.
        - To calculate the exact value of a spell at different levels of the passive see the next tab. 

    === "Formula"

        - Formula 
            - MP Cost = `⌊(Base MP x (100 - R)) / 100⌋`
        - Terms
            - Base MP = The cost of the spell at any level. 
            - R = The MP Reduction % from the table (10% to 35%). Other MP cost-down effects add to R.
        - Floor Function (⌊ ⌋)  
            - The formula uses a floor function. The calculated value is rounded -down- to the nearest whole number independent of its decimal value. 
            - For example, if the calculated MP Cost = 3.84, then the MP cost would be rounded down to 3.  
            - MP cost can never go below 1. 
        - Example 
            - A 20 MP spell with Way of the Priest Lv7 (R = 35) = ⌊(20 x (100 - 35)) / 100⌋ = ⌊1300 / 100⌋ = 13 MP.
        - Soft Cap 
            - If the total R from all sources goes above 55%, only 30% of the amount above 55 counts.
            - Way of the Priest alone (max 35%) never reaches the cap.
            
### Mage

=== "Stats" 

    <div class="nofilter-table nosort-table" markdown>
    
    | Passive Name &emsp; &emsp; &emsp;     | Inherit  &emsp; &emsp; &emsp; &emsp;  | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 | 
    |:------------------|:---------|----|----|----|----|----|----|----|
    | Detection Up      |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    | Magic Detection   |          | 6  | 2 (8)  | 4 (12) | 2 (14)  | 4 (18)  | 2 (20)  | 5 (25) |
    | Magic Power Up    |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    | MP Up             |          | 4  | 6 (10) | 8 (18) | 10 (28) | 12 (40) | 14 (54) | 6 (60) |
    
     </div>

     - Note that Magic Detection is <Mage Specific> and does not apply if the unit has been class changed. It also works for Mage of the Black Rod and Tall Mage. 

=== "Thaumaturgy"

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2     | Lv3     | Lv4     | Lv5     | Lv6     | Lv7     |
    |:------------------|-----|---------|---------|---------|---------|---------|---------|
    | Damage Reduction % &emsp; &emsp; &emsp;&emsp; &emsp;  | 10% | 2% (12%)| 4% (16%)| 2% (18%)| 5% (23%)| 2% (25%)| 5% (30%)|

    </div>

    - Damage reduction %s are the same across all Types (elements). 
    - Largest gains are at Level 5 and Level 7. 
    - Only applies to attacks of the matching Type. Fire Thaumaturgy does nothing against a Water attack.
    - A normal attack takes the Type of the attacker. Most enemies' normal attacks have no Type, so Thaumaturgy does not apply. Enemies with a Type on their normal attack (for example the Black Dragon, Fire Dragon, and Black Dragon of the Depths) do trigger it.
    - Untyped Thaumaturgy only reduces attacks marked as Untyped. It does not reduce hits that have no Type at all.
    - Several sources of the same Type (Thaumaturgy, gear) add together. Past a total of -100%, only half of the extra counts.   

=== " Way of the Mage" 

    === "Skill Levels" 
    
        <div class="nofilter-table nosort-table" markdown>
        
        | MP Reduction % &emsp; &emsp; &emsp;            | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 | 
        |:--------------------------|-----|-----|-----|-----|-----|-----|-----|
        | Per Level                 | 10% | 4%  | 4%  | 4%  | 4%  | 4%  | 5%  |    
        | Total                     | 10% | 14% | 18% | 22% | 26% | 30% | 35% |    
    
        </div>
    
        - 10% reduction at Level 1. 
        - All subsequent levels are an additional 4% for levels 2-6, and 5% at Level 7. 
        - Only reduces the MP cost of attack, stat debuff, and status ailment spells.
        - To calculate the exact value of a spell at different levels of the passive see the next tab. 
    
    === "Formula"
    
        - Formula 
            - MP Cost = `⌊(Base MP x (100 - R)) / 100⌋`
        - Terms
            - Base MP = The cost of the spell at any level. 
            - R = The MP Reduction % from the table (10% to 35%). Other MP cost-down effects add to R.
        - Floor Function (⌊ ⌋)  
            - The formula uses a floor function. The calculated value is rounded -down- to the nearest whole number independent of its decimal value. 
            - For example, if the calculated MP Cost = 3.84, then the MP cost would be rounded down to 3.  
            - MP cost can never go below 1. 
        - Example 
            - A 20 MP spell with Way of the Priest Lv7 (R = 35) = ⌊(20 x (100 - 35)) / 100⌋ = ⌊1300 / 100⌋ = 13 MP.       
        - Soft Cap 
            - If the total R from all sources goes above 55%, only 30% of the amount above 55 counts.
            - Way of the Mage alone (max 35%) never reaches the cap.
        - Data 
            - Base MP data from 63 spells from Lv1-7 against Lv1-7 Way of the Mage. Total of 441 data points. 
            - The Way of the Priest uses the exact same formula. 

### Ninja

=== "Stats"

    <div class="nofilter-table nosort-table" markdown>
    
    | Passive Name &emsp; &emsp; &emsp; &emsp;     | Inherit  &emsp; &emsp; &emsp; &emsp;  | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 | 
    |:----------------|:---------|----|----|----|----|----|----|----|
    | Evasion Up      |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    | SP Up           |          | 4  | 6 (10) | 8 (18) | 10 (28) | 12 (40) | 14 (54) | 6 (60) |
    | Surety Up       |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25) |
    
     </div>

=== "Art of Assasination" 

    <div class="nofilter-table nosort-table" markdown>

    | Critical Chance % &emsp; &emsp; &emsp; &emsp; | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 | 
    |:----------------|----|----|----|----|----|-----|-----|
    | Weapon          | 2% | 3% | 4% | 5% | 6% | 7%  | 8%  |
    | Bare-Handed     | 4% | 6% | 8% | 10% | 15% | 17% | 20% |

    </div>

    - Only activates on normal attacks. It is rolled per hit, so multi-hit gacha weapons like the Citrus-Blossom Hairpin (Yuzu) and Raven Daggers (Aldric) increase your chances.    
    - The Bare-Handed row is the full base value (the weapon value plus the bare-handed bonus).
    - Formula, step 1: Base Chance = `Table % + ⌊(DEX x 8) / 100⌋`. Every 100 DEX adds +8%.
    - Formula, step 2: Final % = `(Enemy Critical Tolerance % / 100) x (Base Chance + ((Luck - 1) x 0.05))`
        - Enemies have no Luck stat, so the game counts them as 1. The Luck part is `(Luck - 1) x 0.05`, up to a max of +5% (at 101 Luck or higher).
        - +2% if your attack's element is strong against the enemy, -2% if it is weak.
    - Example: Lv7 with a weapon, 100 DEX, 50 Luck, enemy tolerance 100% = (100 / 100) x (8 + 8 + ((50 - 1) x 0.05)) = 8 + 8 + 2.45 = 18.45%.
    - Other
        - Scales off Dexterity, with a small bonus from Luck. 
        - There is no fixed cap. 
        - "Bare-handed" means not having a weapon equipped in either hand. 
    
=== "Empty Husk" 

    <div class="nofilter-table nosort-table" markdown>
    
    | Proc Chance % &emsp; &emsp; &emsp; &emsp;  | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |--------------------------|-----|-----|-----|-----|-----|-----|-----|
    | Armor                    | 8%  | 10% | 12% | 14% | 16% | 18% | 20% |
    | No Armor                 | 15% | 17% | 19% | 21% | 23% | 25% | 30% |
    
    </div>

    Mechanics
    
    - Empty Husk rolls first, before the normal Evasion check. If it fails, the normal Evasion check still happens.
    - It is a flat % and does not scale with any stat.
    - "Armor" means any equipped item that is not a weapon (Head, Hand, Body, Shield, Foot, or Accessory). The No Armor chance only applies when the unit has nothing equipped except weapons.
    - Works alongside Concealment, which uses the same dodge effect. Each one rolls separately, and the attack is dodged if any of them succeeds. The chances do not add together.
        - Combined chance = `100% - ((100% - Empty Husk %) x (100% - Concealment %))`
        - Example: Empty Husk Lv7 with armor (20%) and Concealment Lv1 with armor (50%) = 100% - (80% x 50%) = 60%.

=== "Ninja Dual Wield" 

    <div class="nofilter-table nosort-table" markdown>
    
    | Off-Hand Only                | Lv1  | Lv2  | Lv3  | Lv4  | Lv5  | Lv6  | Lv7  |
    |------------------------------|------|------|------|------|------|------|------|
    | Basic Attack: DMG Reduction | 55%  | 51%  | 47%  | 43%  | 39%  | 35%  | 31%  |
    | Skills: ATK Contribution &emsp; &emsp; &emsp; &emsp; | 20%  | 24%  | 28%  | 32%  | 36%  | 40%  | 45%  |
    | Evasion Penalty              | 15%  | 15%  | 15%  | 15%  | 15%  | 15%  | 15%  |
    | Action Speed Penalty         | 15%  | 15%  | 15%  | 15%  | 15%  | 15%  | 15%  |
    
    </div>

    - Daggers and Kunai only.
    - Dual-wielding has no impact on your Main Hand (MH) damage. It does have 2 sets of penalties for the Off-Hand (OH) depending on the type of attack.  
    - For basic attacks the damage is reduced by 55% at Level 1. Example: A 100 damage attack would be reduced to 45 damage at Level 1. The penalty decreases per skill level. 
        - The 55% is subtracted from your total damage bonus, not multiplied. Other damage-up effects are added first, then the 55% comes off.
    - For attack skills things become more complicated. A percent of the OH's Attack Power (20% at Level 1) is added to the MH Attack Power before it goes through the damage pipeline calculation. 
        - Formula: ATK for skills = `MH ATK + ⌈OH ATK x (ATK Contribution % / 100)⌉` (rounded up).
    - In practice, higher OH Attack Power lets you hit a skill's soft caps faster. The % added increases with each skill level. 
    - The -15% penalty is taken from the unit's base Evasion and base Action Speed directly, not from the SPD trait. It only applies while dual wielding.
        - The penalty is rounded in your favor. Example: base Evasion 33 loses 4, not 5.  

=== "Vitality Jutsu" 

    <div class="nofilter-table nosort-table" markdown>
    
    |                              | Lv1  | Lv2  | Lv3  | Lv4  | Lv5  | Lv6  | Lv7  |
    |------------------------------|------|------|------|------|------|------|------|
    | ATK Power % &emsp; &emsp; &emsp; &emsp; | 10%  | 11%  | 13%  | 14%  | 16%  | 17%  | 20%  |

    </div>

    - Values are for 100% HP. The bonus shrinks as HP drops and reaches 0 at 5% HP or below.
    - Formula: Bonus % = `⌈Table % x ((HP% - 5) / 95)⌉` (rounded up).
    - Example: Lv7 at 50% HP = ⌈20 x (45 / 95)⌉ = 10%.
    - Adds to your other damage bonuses (it is not multiplied on top of them). 
    - Applies to all damage sources, including spells. 

=== "Essence of the Ninjato" 

    <div class="nofilter-table nosort-table" markdown>
    
    | Effect                    | Lv1 | 
    |---------------------------|--------------------|
    | Attack Ratio              | 1.0                | 
    | Evasion Ratio             | 0.5                | 
    | Surety from Evasion Ratio | 0.1 + 0.05 + 0.05  | 
    
    </div>
    
    - Skill is capped at level 1
    - Ninjato only.
    - Damage: Effective Attack = `⌈(ATK x 1.0) + (EVA x 0.5)⌉` (rounded up).
    - Surety comes from three parts that add together:
        - ⌊EVA x 0.10⌋, up to 15
        - ⌊EVA x 0.05⌋, up to 25
        - ⌊EVA x 0.05⌋, no cap
    - Example: 200 EVA = 15 + 10 + 10 = +35 Surety.
    - The Surety bonus is added before the attack and removed at the end of the turn, it does not continue to stack.

=== "Gale" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |:------------------|-----|-----|-----|-----|-----|-----|-----|
    | Attack Power &emsp; &emsp; &emsp; &emsp; | 10  | 15  | 20  | 25  | 30  | 35  | 40  |
    | Attack Power %    | 10% | 10% | 15% | 15% | 20% | 20% | 25% |

    </div>

    - When the user evades an attack, Attack Power goes up for 2 turns.
    - Gives both a flat bonus and a % of base Attack Power.

=== "Linked Steps, Relentless Assault" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |:------------------|-----|-----|-----|-----|-----|-----|-----|
    | Damage Up % &emsp; &emsp; &emsp; &emsp; | 15% | 17% | 20% | 22% | 25% | 27% | 30% |

    </div>

    - If an action defeats an enemy, the next action deals more damage. An action that defeats nothing turns the bonus off again.
    - Random-target skills check every hit: a hit that defeats its target turns the bonus on for the later hits, and a hit that doesn't turns it off.
    - Adds to your other damage bonuses (it is not multiplied on top of them).


### Samurai 

=== "Back-Against-the-Water-Formation" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2    | Lv3    | Lv4    | Lv5    | Lv6    | Lv7     |
    |:------------------|-----|--------|--------|--------|--------|--------|---------|
    | Attack Power % &emsp; &emsp; &emsp; &emsp; |  4% | 1% (5%)  | 1% (6%)  | 1% (7%)  | 1% (8%)  | 1% (9%)  | 1% (10%)  |
    | Magic Power %     |  4% | 1% (5%)  | 1% (6%)  | 1% (7%)  | 1% (8%)  | 1% (9%)  | 1% (10%)  |

    </div>

    - Must be at or below 50% HP to activate. HP% is evaluated at the start of each of your turns and lasts 1 turn, so it can trigger multiple times in a fight. 
    - The bonus is a % of base Attack Power and base Magic Power, not a flat amount. At Level 1, 4% is small, so it can look flat in testing.
    - Formula: Bonus = `⌈(Base Stat x %) / 100⌉` (rounded up).
    - Example: 200 base ATK at Level 7 = +20 ATK.

=== "Concentration" 

    <div class="nofilter-table nosort-table" markdown>

    |                          | Lv1 | Lv2    | Lv3    | Lv4    | Lv5    | Lv6    | Lv7    |
    |:-------------------------|-----|--------|--------|--------|--------|--------|--------|
    | Max ATK / MAG Bonus % &emsp; &emsp; &emsp; |  15% | 16% | 17% | 18% | 19% | 20% | 21% |
    | Turns to Reach Max       |  30 |     30 |     30 |     30 |     30 |     30 |     30 |

    </div>

    - Attack Power and Magic Power go up a little every turn, as a % of the stat. The bonus reaches its max after 30 turns.
    - Formula: Bonus % = `⌊((Turns Passed - 1) / 30) x Max %⌋` (rounded down), then the Max % from turn 31 on.
    - Example: Level 1 gains about +1% every 2 turns, and reaches +15% after 30 turns.
    - The effect resets if you change equipment. 
    
=== "Divine Path" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |:------------------|-----|-----|-----|-----|-----|-----|-----|
    | Modifier &emsp; &emsp; &emsp; &emsp;          | 65% | 66% | 67% | 68% | 69% | 70% | 71% |

    </div>

    - Samurai damage scales off both ATK Power and MAG Power. 
    - Effective Damage = `Modifier x (ATK Power + MAG Power)` 
    - At Level 1, Effective Damage = `0.65 x (ATK Power + MAG Power)`
    - Higher levels increase the modifier % being used. Each level is a 1% increase. 
    - The result is rounded up.
    - Samurai and Samurai of the Black Rod only. Applies to physical attacks.
    
=== "Thousandfold Grip"

    <div class="nofilter-table nosort-table" markdown>
    
    |                   | Lv1 | Lv2     | Lv3     | Lv4     | Lv5     | Lv6     | Lv7     |
    |:------------------|-----|---------|---------|---------|---------|---------|---------|
    | Surety &emsp; &emsp; &emsp; &emsp; |  10 | 1 (11) | 1 (12) | 1 (13) | 1 (14) | 1 (15) | 2 (17) |
    
    </div>

    - Gives flat Surety: `SUR + Table Value`.
    - Each level gives +1, and Level 7 gives +2.
    - Restrictions: an Odachi must be equipped, and it only activates when using an Odachi skill.

=== "Mysta Energy Manipulation"

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2    | Lv3    | Lv4    | Lv5    | Lv6    | Lv7    |
    |:------------------|-----|--------|--------|--------|--------|--------|--------|
    | Magic Power &emsp; &emsp; &emsp; &emsp;       |  30 | 3 (33) | 5 (38) | 3 (41) | 5 (46) | 3 (49) | 5 (54) |

    </div>

    - Flat increase to MAG Power.
    - Requires a Katana or Odachi. Samurai and Samurai of the Black Rod only.

=== "Anticipation"

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |:------------------|-----|-----|-----|-----|-----|-----|-----|
    | Evasion &emsp; &emsp; &emsp; &emsp;   | 15  | 17  | 20  | 22  | 25  | 27  | 30  |
    | Evasion %         | 8%  | 9%  | 10% | 11% | 12% | 13% | 15% |

    </div>

    - When the same enemy attacks you again with a physical attack, your Evasion goes up against that enemy.
    - Gives both a flat bonus and a % of base Evasion: `Flat + ((Base EVA x %) / 100)`.
    - Removed when you take a hit.
    - Requires a Katana. Samurai and Samurai of the Black Rod only. 

### Ranger

=== "Stats" 

    <div class="nofilter-table nosort-table" markdown>
    
    | Passive Name &emsp; &emsp; &emsp;     | Inherit  &emsp; &emsp; &emsp; &emsp;  | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 | 
    |:----------------|:---------|----|----|----|----|----|----|----|
    | Accuracy Up     |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25)  |
    | Detection Up    |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25)  |
    | Evade Trap Up   |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25)  |
    
     </div>

=== "Second Arrow" 

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2    | Lv3    | Lv4    | Lv5    | Lv6    | Lv7     |
    |:------------------|-----|--------|--------|--------|--------|--------|---------|
    | Proc Chance &emsp; &emsp; &emsp; &emsp; | 4%  | 1% (5%) | 1% (6%) | 1% (7%) | 1% (8%) | 1% (9%) | 1% (10%) |

    </div>

    - When attacking with a normal attack or attack skill and there is more than one enemy, there is a chance to hit a different enemy instead.
    - Table values are the base proc chance and do not include the Luck bonus.
    - Formula: Proc Chance % = `Base + (Luck x 0.08)`. The decimal is kept.
    - Luck here is the unit's own Luck, including passive Luck bonuses. Luck buffs gained during battle do not count.
    - Example: Lv7 with 50 Luck = 10 + 4 = 14%.

=== "Sniper" 

    <div class="nofilter-table nosort-table" markdown>
    
    |                   | Lv1   | Lv2   | Lv3   | Lv4   | Lv5   | Lv6   | Lv7   |
    |:------------------|-------|-------|-------|-------|-------|-------|-------|
    | Attack Power &emsp; &emsp; &emsp; &emsp; &emsp;      | 0.50x | 0.50x | 0.50x | 0.50x | 0.50x | 0.50x | 0.50x |
    | Accuracy          | 1.50x | 1.52x | 1.54x | 1.56x | 1.58x | 1.60x | 1.62x |
    
    </div> 

    - Ranger uses a completely different damage formula than other classes. 
    - Formula: Effective Attack = `⌈(Attack Power x 0.50) + (Accuracy x Modifier)⌉` (rounded up). Modifier = 1.50 at Level 1.
    - The Attack power modifier is held constant at 0.50 for all levels. Only the Accuracy modifier increases. 
    - The Accuracy modifier goes up by exactly 2% per level, including Level 7 (1.62x).
    - Example: Lv1 with 200 ATK and 100 ACC = ⌈100 + 150⌉ = 250 Effective Attack. 

### Monk

=== "Stats" 

    <div class="nofilter-table nosort-table" markdown>
    
    | Passive Name &emsp; &emsp; &emsp;     | Inherit  &emsp; &emsp; &emsp; &emsp;  | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 | 
    |:----------------|:---------|----|----|----|----|----|----|----|
    | Accuracy Up     |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25)  |
    | Evasion Up      |          | 2  | 2 (4)  | 4 (8)  | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25)  |
    
     </div>

=== "Way of Ki Refinement" 

    - Learned at Monk Lv1. One level only. Monk-specific.
    - Lets normal attacks build Kindled Spirit, and adds to the Kindled Spirit built by skills.
    - Kindled Spirit caps at 300 and starts each battle at 0.

    <div class="nofilter-table nosort-table" markdown>

    |                                   | Lv1 |
    |:----------------------------------|-----|
    | Kindled Spirit per Attack (flat) &emsp; &emsp; | 5   |
    | Kindled Spirit from Skills        | +10% |

    </div>

=== "The Willow Snaps Back" 

    - Parry: When hit by a single-target physical attack, it has a chance to cut the damage taken. 
    - Counter: When the Monk evades a single-target close or mid-range attack, it has a chance to counterattack.
    - Counterattacks build Kindled Spirit.
    - The counterattack hits 1 enemy for 100% ATK + 10 per hit, using the weapon's hit count.

    <div class="nofilter-table nosort-table" markdown>

    |                          | Lv1  | Lv2  | Lv3  | Lv4  | Lv5  | Lv6  | Lv7  |
    |:-------------------------|------|------|------|------|------|------|------|
    | Parry: Damage Taken &emsp; &emsp; | -20% | -25% | -30% | -35% | -40% | -45% | -50% |
    | Counter: Base Chance     | 20%  | 22%  | 25%  | 27%  | 30%  | 32%  | 35%  |

    </div>

    - Counter chance also rises with Luck. The Luck factor is 8 at every level, which means +0.08% per point of Luck.
        - Formula: Counter Chance % = `Base Chance + (Luck x 0.08)`. The decimal is kept.
        - Example: Lv1 with 50 Luck = 20% + (50 x 0.08) = 20% + 4% = 24%.
        - Example: Lv7 with 100 Luck = 35% + (100 x 0.08) = 35% + 8% = 43%.    
    - The parry chance depends on the Monk's Dexterity and Luck against the enemy's Accuracy. Base 15%, minimum 10%, maximum 95%.

=== "Way of the Pressure Point" 

    - Learned at Monk Lv9. One level only. Monk-specific.
    - Gives normal attacks a chance to build Break, and raises the Break built by skills.
    - Building Break on the same enemy several times in a row gives less each time: 100% → 50% → 25%. This resets when that enemy takes an action.
    - Broken enemies lose Evasion for 2 turns:
        - Evasion -5 (flat) and -25% of base Evasion.
    - Break is not permanent. It goes down by 5 at the start of each of the enemy's turns, and also slowly as time passes in battle.
    - Each Break hit varies a little at random (90% to 110% of its normal amount). A critical hit builds 120%.
    
=== "No Thought, No Delusion" 

    - At the start of the Monk's turn, it has a chance to cure one listed status.

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |:------------------|-----|-----|-----|-----|-----|-----|-----|
    | Cure Chance &emsp; &emsp; &emsp; | 15% | 18% | 23% | 26% | 31% | 35% | 40% |
    | Cures             | Confusion, Charm | Confusion, Charm | + Fear | + Fear | + Fear | + Fear | + Fear |

    </div>

    - Cures at most 1 status per turn.

=== "Secret Art of Energy Release" 

    - Raises the damage of Energy Release Techniques (skills tagged "Rush", such as Thousandfold Ferocity).

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |:------------------|-----|-----|-----|-----|-----|-----|-----|
    | Damage Up &emsp; &emsp; &emsp;  | 30% | 32% | 33% | 35% | 37% | 38% | 40% |

    </div>

=== "Lingering Break" 

    - When an enemy becomes Broken, part of its Break stays on it afterwards.

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |:------------------|-----|-----|-----|-----|-----|-----|-----|
    | Break Kept &emsp; &emsp; &emsp; | 20% | 22% | 25% | 28% | 30% | 32% | 35% |

    </div>

## Legendary 

### Adam - Wisdom of Truth

- Wisdom of Truth provides two benefits:
    - Nullifies the damage penalty of attacking an enemy with an element it is resistant to.
    - Fixed damage reduction (DR) % that procs off the Luck stat.
- The DR % is fixed at all levels. It is 50% for Adam and 30% as an inherit. This DR applies to any source of damage.
- Stacks with Way of the Knight, Sanctuary's Blessing, and the Knight Cloak accessory.
- The proc chance scales with Luck, and the Luck part doubles at Level 4. See the Proc Chance Formula tab. This is one of the single most powerful things you can do to improve a unit's survivability. 

=== "Self"

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |:------------------|-----|-----|-----|-----|-----|-----|-----|
    | Base Proc Chance % | 25% | 28% | 32% | 35% | 40% | 45% | 50% |
    | Scaling Factor    | 40% | 40% | 40% | 80% | 80% | 80% | 80% |
    | Damage Reduction &emsp; &emsp; &emsp;  | 50% | 50% | 50% | 50% | 50% | 50% | 50% |
    | MP Up             | -   | -   | -   | -   | -   | -   | 20  |

    </div>
    
=== "Inherited"

    <div class="nofilter-table nosort-table" markdown>

    |                   | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | 
    |:------------------|-----|-----|-----|-----|-----|-----|
    | Base Proc Chance % | 0%  | 20% | 25% | 30% | 35% | 40% | 
    | Scaling Factor    | 40% | 40% | 40% | 80% | 80% | 80% | 
    | Damage Reduction &emsp; &emsp; &emsp; | 30% | 30% | 30% | 30% | 30% | 30% | 

    </div>

=== "Proc Chance Formula" 

    - Proc Chance % = `Base % + ((Luck x Scaling Factor) / 100)`. The decimal is kept.
    - Base % and Scaling Factor are in the Self and Inherited tabs. The Scaling Factor doubles from 40% to 80% at Level 4.
    - At Level 1 this is:
        - Adam: `25 + (0.40 x Luck)`
        - Inherited: `0 + (0.40 x Luck)`
    - Luck here is the unit's own Luck, including passive Luck bonuses. Luck buffs gained during battle do not count.
    - Example: Adam Lv4 with 50 Luck = 35% + ((50 x 80) / 100) = 35% + 40% = 75%. 

### Aldric - Wisdom of the Crafty Old Dwarf 

- Disarm Trap gives both a flat bonus and a % of base Disarm Trap.

=== "Self"

    <div class="nofilter-table nosort-table" markdown>
 
    |                   | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |:------------------|-----|---------|---------|---------|---------|---------|---------|
    | Detect            | 2   | 2 (4)   | 4 (8)   | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25)  |
    | Disarm Trap       | 4   | 2 (6)   | 4 (10)  | 2 (12)  | 2 (14)  | 6 (20)  | 4 (24)  |
    | Disarm Trap %     | 2%  | 3%      | 4%      | 5%      | 6%      | 7%      | 8%      |
    | Evade Trap        | 2   | 2 (4)   | 4 (8)   | 4 (12)  | 4 (16)  | 4 (20)  | 5 (25)  |
    | Trapophobia Resist &emsp; &emsp; &emsp;  | 15  | 5 (20)  | 5 (25)  | 5 (30)  | 5 (35)  | 5 (40)  | 5 (45)  |

    </div>  
 
=== "Inherited"

    <div class="nofilter-table nosort-table" markdown>

    |                    | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | 
    |:------------------|-----|---------|---------|---------|---------|---------|
    | Detect            | 1   | 1 (2)   | 2 (4)   | 2 (6)   | 2 (8)   | 2 (10)  | 
    | Disarm Trap       | 2   | 2 (4)   | 2 (6)   | 2 (8)   | 2 (10)  | 2 (12)  | 
    | Disarm Trap %     | 1%  | 1%      | 2%      | 2%      | 3%      | 4%      | 
    | Evade Trap        | 1   | 1 (2)   | 2 (4)   | 2 (6)   | 2 (8)   | 2 (10)  | 
    | Trapophobia Resist &emsp; &emsp; &emsp;   | 10  | 3 (13)  | 2 (15)  | 3 (18)  | 2 (20)  | 5 (25)  | 

    </div>  

### Alice - Blessing of Agora

- Adds extra turns to the stat buffs and debuffs the user applies.
- Does not extend passive effects, trap skills, or effects marked as not extendable.

=== "Self" 

    <div class="nofilter-table nosort-table" markdown>
    
    |                     | Lv1  | Lv2     | Lv3     | Lv4     | Lv5     | Lv6     | Lv7     |
    |---------------------|------|---------|---------|---------|---------|---------|---------|
    | Additional Turns &emsp; &emsp; &emsp;    | 1    | -       | 1       | -       | 1       | -       | 1       |
    | Total Turns         | 1    | 1       | 2       | 2       | 3       | 3       | 4       |
    | MP Up               | 10   | 4 (14)  | 4 (18)  | 4 (22)  | 4 (26)  | 4 (30)  | 4 (34)  |
    
    </div>

=== "Inherited"

    <div class="nofilter-table nosort-table" markdown>
    
    |                     | Lv1  | Lv2     | Lv3     | Lv4     | Lv5     | Lv6     |
    |---------------------|------|---------|---------|---------|---------|---------|
    | Additional Turns &emsp; &emsp; &emsp;   | 1    | -       | -       | -       | 1       | -       |
    | Total Turns         | 1    | 1       | 1       | 1       | 2       | 2       |
    | MP Up               | -    | 4       | 4 (8)   | 4 (12)  | 4 (16)  | 4 (20)  |
    
    </div>

### Alt Alice - Grace of the Dark One

- When the user performs a skill or casts a spell, there is a chance to refund the full SP/MP cost paid, up to 40.
- Works on both SP and MP skills. The chance is the table value and does not scale with any stat.

=== "Self" 

    <div class="nofilter-table nosort-table" markdown>
    
    |                     | Lv1  | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | Lv7 |
    |---------------------|------|-----|-----|-----|-----|-----|-----|
    | Proc Chance % &emsp; &emsp; &emsp;      | 6%   | 7%  | 8%  | 9%  | 10% | 11% | 12% |
    
    </div>

=== "Inherited"

    <div class="nofilter-table nosort-table" markdown>
    
    |                     | Lv1  | Lv2 | Lv3 | Lv4 | Lv5 | Lv6 | 
    |---------------------|------|-----|-----|-----|-----|-----|
    | Proc Chance % &emsp; &emsp; &emsp;      | 4%   | 5%  | 6%  | 7%  | 8%  | 9%  | 
    
    </div>

### Debra - Blessing of the Beastfolk Goddess 

=== "Self"

    <div class="nofilter-table nosort-table" markdown>
 
    |                   | Lv1 | Lv2    | Lv3    | Lv4    | Lv5     | Lv6     | Lv7     |
    |:------------------|-----|--------|--------|--------|---------|---------|---------|
    | SP Recovery       | 4   | 1 (5)  | 2 (7)  | 1 (8)  | 2 (10)  | 1 (11)  | 2 (13)  |
    | Attack Power &emsp; &emsp; &emsp;      | -   | -      | 6      | 2 (8)  | 4 (12)  | 2 (14)  | 4 (18)  |

    </div>
 
=== "Inherited"

    <div class="nofilter-table nosort-table" markdown>
 
    |                   | Lv1 | Lv2    | Lv3    | Lv4    | Lv5     | Lv6     | 
    |:------------------|-----|--------|--------|--------|---------|---------|
    | SP Recovery       | 2   | 1 (3)  | 1 (4)  | 1 (5)  | 1 (6)   | 1 (7)   | 
    | Attack Power &emsp; &emsp; &emsp;      | -   | -      | 5      | 2 (7)  | 3 (10)  | 2 (12)  | 

    </div>

### Lanaville - Queen of War and Love 

- Restores a flat amount of HP (the table value) to every ally after each battle you win. It always triggers.

=== "Self" 

    <div class="nofilter-table nosort-table" markdown>
    
    |                                | Lv1  | Lv2      | Lv3      | Lv4      | Lv5      | Lv6      | Lv7      | 
    |:-------------------------------|-----|---------|---------|---------|---------|---------|---------|
    | HP Recovery &emsp;  &emsp; &emsp; &emsp;  | 12  | 10 (22) | 12 (34) | 10 (44) | 14 (58) | 10 (68) | 17 (85) |

    </div> 

=== "Inherited" 

    <div class="nofilter-table nosort-table" markdown>

    |                                | Lv1 | Lv2    | Lv3    | Lv4    | Lv5    | Lv6    |
    |:-------------------------------|-----|--------|--------|--------|--------|--------|
    | HP Recovery &emsp;  &emsp; &emsp; &emsp; | 6   | 5 (11) | 6 (17) | 6 (23) | 7 (30) | 8 (38) | 
    
    </div> 

### Yekaterina - Eye of Kalshum

=== "Self" 

    <div class="nofilter-table nosort-table" markdown>
    
    |                       | Lv1 | Lv2  | Lv3   | Lv4    | Lv5    | Lv6    | Lv7    |
    |:----------------------|-----|------|-------|--------|--------|--------|--------|
    | Detect Up             | 2   | 2 (4)| 4 (8) | 4 (12) | 4 (16) | 4 (20) | 4 (25) |
    | Ambush Nullification &emsp; &emsp; &emsp; &emsp; | 33% | 36%  | 41%   | 45%    | 50%    | 54%    | 60%    |
    
    </div>
    
=== "Inherited" 

    <div class="nofilter-table nosort-table" markdown>
    
    |                       | Lv1 | Lv2   | Lv3   | Lv4    | Lv5   | Lv6    | 
    |:----------------------|-----|-------|-------|--------|-------|--------|
    | Detect Up             | 1   | 1 (2) | 2 (4) | 2 (6)  | 2 (8) | 2 (10) | 
    | Ambush Nullification &emsp; &emsp; &emsp; &emsp;  | 16% | 19%   | 23%   | 26%    | 31%   | 35%    | 
    
    </div>

## Anonymous 

=== "Per Level" 

    <div class="nofilter-table nosort-table narrow-table" markdown>
    
    | Name &emsp; &emsp; &emsp; &emsp;           | Stat     | Lv1| Lv2| Lv3| Lv4 | Lv5 | Lv6 | Lv7 | L8 | L9 | Lv10| Lv11| Lv12| Lv13| Lv14|
    | :------------ | :------- | --| --| --| ---| ---| ---| ---| ---| ---| ---| ---| ---| ---| -- |
    | Beast-Thi     | Accuracy            | 2 | 1 | 1 | 1  | 2  | 1  | 1  | 1  | 1  | 3  | 1  | 1  | 2  | 2  | 
    | Dwarf-Kni     | HP                  | 4 | 2 | 2 | 2  | 4  | 2  | 2  | 2  | 2  | 6  | 2  | 2  | 4  | 4  |
    | Elf-Mag       | Magic Power         | 2 | 1 | 1 | 1  | 2  | 1  | 1  | 1  | 1  | 3  | 1  | 1  | 2  | 2  |
    | Elf-Pri       | Divine Power        | 2 | 1 | 1 | 1  | 2  | 1  | 1  | 1  | 1  | 3  | 1  | 1  | 2  | 2  |
    | Elf-Ran       | SP                  | 1 | 1 | 1 | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 1  |
    | Human-Fig     | Attack Power        | 2 | 1 | 1 | 1  | 2  | 1  | 1  | 1  | 1  | 3  | 1  | 1  | 2  | 2  |
    | Human-Nin     | Action Speed        | 1 | 1 | 1 | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 1  |
    | Human-Pri     | MP                  | 2 | 1 | 1 | 1  | 2  | 1  | 1  | 1  | 1  | 3  | 1  | 1  | 2  | 2  |
    | Human-Sam     | Attack + Magic Power &emsp; &emsp; &emsp; | 1 | 1 | 1 | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 1  | 1  |
        
    </div>

=== "Totals" 

    <div class="nofilter-table nosort-table narrow-table" markdown>
    
    | Name &emsp; &emsp; &emsp; &emsp;         | Stat     | Lv1| Lv2| Lv3| Lv4 | Lv5 | Lv6 | Lv7 | L8 | L9 | Lv10| Lv11| Lv12| Lv13| Lv14|
    | :------------ | :------- | --| --| --| ---| ---| ---| ---| ---| ---| ---| ---| ---| ---| -- |
    | Beast-Thi     | Accuracy           | 2 | 3 | 4 | 5  | 7  | 8  | 9  | 10 | 11 | 14 | 15 | 16 | 18 | 20 |
    | Dwarf-Kni     | HP                 | 4 | 6 | 8 | 10 | 14 | 16 | 18 | 20 | 22 | 28 | 30 | 32 | 36 | 40 |
    | Elf-Mag       | Magic Power        | 2 | 3 | 4 | 5  | 7  | 8  | 9  | 10 | 11 | 14 | 15 | 16 | 18 | 20 |
    | Elf-Pri       | Divine Power       | 2 | 3 | 4 | 5  | 7  | 8  | 9  | 10 | 11 | 14 | 15 | 16 | 18 | 20 |
    | Elf-Ran       | SP                 | 1 | 2 | 3 | 4  | 5  | 6  | 7  | 8  | 9  | 10 | 11 | 12 | 13 | 14 |
    | Human-Fig     | Attack Power      | 2 | 3 | 4 | 5  | 7  | 8  | 9  | 10 | 11 | 14 | 15 | 16 | 18 | 20 |
    | Human-Nin     | Action Speed       | 1 | 2 | 3 | 4  | 5  | 6  | 7  | 8  | 9  | 10 | 11 | 12 | 13 | 14 |
    | Human-Pri     | MP                 | 2 | 3 | 4 | 5  | 7  | 8  | 9  | 10 | 11 | 14 | 15 | 16 | 18 | 20 |
    | Human-Sam     | Attack + Magic Power &emsp; &emsp; &emsp; | 1 | 2 | 3 | 4  | 5  | 6  | 7  | 8  | 9  | 10 | 11 | 12 | 13 | 14 |
    
    </div>

## Other

### Chest Opening

- The two primary passives related to chest opening are Treasure Trap Detection Skill (Bakesh inherit) and Treasure Trap Disarm Skill (Jean inherit). They are both learned by the Thief class. 
- The passives increase the two stats - Find and Disarm - that you see when opening a chest.
- It takes 32 copies of Jean and Bakesh to max out the passive. It is a significant investment. We suggest you think carefully about who you want to use as your long-term chest opener.
- The exact in-game terms are used. 

#### Treasure Trap Detection Skill

=== "Skill Levels"

    <div class="nofilter-table nosort-table" markdown>
    
    |                 | Lv1   | Lv2   | Lv3   | Lv4   | Lv5   | Lv6   | Lv7   | 
    |:----------------|-------|-------|-------|-------|-------|-------|-------|
    | Flat Bonus      | 30    | 34    | 38    | 42    | 46    | 50    | 55    |
    | Multiplier &emsp; &emsp; &emsp; &emsp;       | 1.10x | 1.10x | 1.12x | 1.12x | 1.14x | 1.14x | 1.16x |
    
     </div>

=== "Basics"

    - Find Trap: A derived stat (from Detect) used to identify whether a chest contains a trap. If a trap is present and detected, then it will trigger the trap disarm mini-game. If not, then the trap will go off, causing damage or inflicting status effects.  
    - Detect: Listed on a unit's Stat page. It is the primary input in the Find Trap formula. The Treasure Trap Detect passive modifies the Detect value, which results in the Find Trap number that you see when you open a chest.    
    - The Treasure Trap Detection Skill at Lv1 provides a significant boost and should be inherited immediately if the unit is not a Thief. 
    - Only the Thief class is able to reach Lv7. The maximum for other classes is Lv6. 

=== "Formulas"

    - Detect 
        - `Detect = (IQ x 0.70) + (Luck x 0.30)`
        - Each class has a different set of [modifiers](./traits-and-stats.md#class-multipliers) for all of the primary Traits, including IQ and Luck. 
        - The Detect value will change when a unit change's classes even if they are both at the same level. 
    - Find Trap 
        - `Find Trap = (Detect x Multiplier) + Flat Bonus`
        - If the unit does not have the Treasure Trap Detect passive (Lv0), then the multiplier is 1.0 and Detect = Find Trap. 

=== "Example: Lv0"

    - Assumptions
        - Detect: 50
        - Treasure Trap Detection Skill Level: 0 (no passive) 
    - Formula: `Find Trap = (Detect x Multiplier) + Flat Bonus`
    - `Find Trap = (50 x 1.0) + 0 = 50`
    - Result: Detect = Find Trap with no passive levels in the skill.

=== "Example: Lv5" 

    - Assumptions
        - Detect: 50 
        - Treasure Trap Detection Skill Level: 5
    - Formula: `Find Trap = (Detect x Multiplier) + Flat Bonus`
    - `Find Trap = (50 x 1.14) + 46 = 103`
    - Result: with Lv5 in the passives the MC's Find Trap is twice as large as his base Detect value.

#### Treasure Trap Disarm Skill

=== "Skill Levels" 

    <div class="nofilter-table nosort-table" markdown>
    
    |                 | Lv1    | Lv2    | Lv3    | Lv4    | Lv5    | Lv6    | Lv7    | 
    |:----------------|-------|-------|-------|-------|-------|-------|-------|
    | Flat Bonus      | 10    | 12    | 16    | 18    | 24    | 26    | 30    |
    | Multiplier &emsp; &emsp; &emsp; &emsp; | 1.10x | 1.10x | 1.12x | 1.12x | 1.14x | 1.14x | 1.16x |
    
     </div>

=== "Basics"

    - Disarm Trap: Located on the Stats page. Only comes into effect if a trap has been successfully identified. It governs the size of the yellow bars during the chest opening mini-game. 
    - Treasure Trap Disarm Skill at Lv1 provides a moderate boost and should be inherited to your chest opener if the unit is not a Thief. 
    - Only the Thief class is able to reach Lv7. The maximum for other classes is Lv6. 

=== "Formula"

    - `Disarm = (Disarm Trap x Multiplier) + Flat Bonus`
    - The multiplier and flat bonus is based on the level of the passive. 
    - If the unit does not have the Treasure Trap Disarm passive (Lv0), then the multiple is 1.0 and the flat bonus = 0. 

=== "Example: Lv0"

    - Assumptions
        - Treasure Trap Disarm Skill Level: 0 (no passive)
        - Disarm Trap: 50 (from Stats page)
    - Formula: `Disarm = (Disarm Trap x Multiplier) + Flat Bonus`
    - `Disarm = (50 x 1.0) + 0 = 50`

=== "Example: Lv5" 

    - Assumptions
        - Treasure Trap Disarm Skill Level: 5
        - Disarm Trap: 50 (from Stats page)
    - `Formula: Disarm = (Disarm Trap x Multiplier) + Flat Bonus`
    - `Disarm = (50 x 1.14) + 24 = 81`


