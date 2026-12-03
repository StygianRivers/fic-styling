# TARTARUS TRIP NUMBER
The Tartarus trip number is included in the link that takes you to Tartarus, and it determines what you see in Tartarus. It determines:
- what party members are available to select
- whether Fuuka is on the team
- what floors you can teleport to ('unlocked')
- what mood Makoto or other party members are in
- the party's level (HP and SP available)
When arriving in Tartarus, the trip number carried over determines which `details` elements are shown. The reader needs to click them to proceed. Those open details can then be used to determine the rest of the Tartarus content.


# GRAPHICAL
- Shuffle Time card graphic
- clock ticking to midnight to transition to Tartarus


# ELIZABETH'S ASSIGNMENTS
There is a tutorial in the Velvet Room about fusing Personas. Once you've learned enough, you get an assignment from Elizabeth about a certain Persona she wants you to fuse. This requires exponentially more Personas with each iteration. The reader can't pick skills for the fused Persona, these are predetermined.

You obtain Personas from Shuffle Time in Tartarus. You can't use these Personas to battle, only for fusion material. You can't register them manually, either, so you have to get all materials in one trip.

When you have the fusion materials necessary(all `details` of finding those Personas open) and enter the Velvet Room, Elizabeth will fuse them and register every Persona used in the compendium. The fused Persona is one you can fight with, and is automatically added to your persona stock forever. The materials are also summonable, but only for further fusion material. (Having the materials to fuse a Persona that Elizabeth names as a necessary material also counts.)

It costs 1,000 yen to summon a Persona. You start every trip with 1,000 yen in your inventory, and you can earn more money from Shuffle Time after you've completed your first assignment.

Track the state of the compendium and the assignment number by naming the last assignment completed. Example: when you fuse King Frost, #kingfrost will be added to your navigation from then on. When you then fuse Kohryu, it will be changed to #kohryu.

Elizabeth recounts tutorials when you select 'Talk' in the Velvet Room. There should be an option for "I can't see any of my fused Personas in the compendium!" (something went wrong with state saves) to which Elizabeth would go oh damn that's probably my bad, tell me which Persona you fused last and I'll update my records. At which point the reader gets to input a Persona name. Only valid Persona names get accepted as state changes. If the reader can't remember, they can always complain about it in the comments and I'll tell them which Persona they're describing.


# PERSONA SUBMENU
The Persona submenu is a separate element from all battles in Tartarus, and is shown when you don't have any Persona `details` open. You start with Orpheus' element open, and the button to close it again(`summary` element) looks like a back arrow. When you close it, you will have no Persona `details` open and therefore be brought to the submenu. You have to pick another in order to close the submenu and get it off your screen. (sticky)

Only Orpheus is shown in the list by default, but when important Personas are canonically fused they'll be shown in the list in subsequent Tartarus trips(like Thanatos in December). Personas fused for Elizabeth's assignments will also be shown in the list in all subsequent Tartarus trips.


# ACTIONS IN BATTLE
In battle, you have 4 options to choose from every turn:
- attack
- guard
- item 
- persona
'attack' is a simple attack with your melee weapon.
'guard' reduces the damage of super effective attacks against you to the default norml amount of damage. It may also prevent ailments and debuffs from taking effect on you.
'item' brings up the consumable items submenu, where you can choose to use one. Whenever you pick up an item(open its `details`) a corresponding `details` element is shown in this submenu. When the `details` elements in the list is opened by selecting it, it disappears from the list and its effect will be transferred by tracking which details have been opened.
'persona' brings up the Persona you currently have equipped. You can see its strengths and weaknesses as well as its skills. A Persona can hold up to eight skills. Alternatively, it can also have passive skills, which do take up a slot but don't cost SP (they're not classed as skills, only as 'passive'.)
The information you're shown about the Persona changes based on the Persona `details` that you currently have open. Each skill needs to be classed correctly, so every slot will contain an empty element for each possible classed skill. Then based on which Persona `details` is open, the text associated with skills (or affinities, for that matter) changes using pseudoelements.

<div class="persona-battle">Skills
                <details class="skill heal">
                    <summary></summary>
                </details>
                <details class="skill heal">
                    <summary></summary>
                </details>
                <details class="skill heal">
                    <summary></summary>
                </details>
                <details class="skill heal">
                    <summary></summary>
                </details>
                <details class="skill heal">
                    <summary></summary>
                </details>
                <details class="skill heal">
                    <summary></summary>
                </details>
                <details class="skill heal">
                    <summary></summary>
                </details>
                <details class="skill heal">
                    <summary></summary>
                </details>
                <details class="skill attack">
                    <summary></summary>
                </details>
                <details class="skill attack">
                    <summary></summary>
                </details>
                <details class="skill attack">
                    <summary></summary>
                </details>
                <details class="skill attack">
                    <summary></summary>
                </details>
                <details class="skill attack">
                    <summary></summary>
                </details>
                <details class="skill attack">
                    <summary></summary>
                </details>
                <details class="skill attack">
                    <summary></summary>
                </details>
                <details class="skill attack">
                    <summary></summary>
                </details>
                <details class="skill buff">
                    <summary></summary>
                </details>
                <details class="skill buff">
                    <summary></summary>
                </details>
                <details class="skill buff">
                    <summary></summary>
                </details>
                <details class="skill buff">
                    <summary></summary>
                </details>
                <details class="skill buff">
                    <summary></summary>
                </details>
                <details class="skill buff">
                    <summary></summary>
                </details>
                <details class="skill buff">
                    <summary></summary>
                </details>
                <details class="skill buff">
                    <summary></summary>
                </details>
                <details class="skill ailment">
                    <summary></summary>
                </details>
                <details class="skill ailment">
                    <summary></summary>
                </details>
                <details class="skill ailment">
                    <summary></summary>
                </details>
                <details class="skill ailment">
                    <summary></summary>
                </details>
                <details class="skill ailment">
                    <summary></summary>
                </details>
                <details class="skill ailment">
                    <summary></summary>
                </details>
                <details class="skill ailment">
                    <summary></summary>
                </details>
                <details class="skill ailment">
                    <summary></summary>
                </details>
                <div class="passive">
                    <summary></summary>
                </div>
                <div class="passive">
                    <summary></summary>
                </div>
                <div class="passive">
                    <summary></summary>
                </div>
                <div class="passive">
                    <summary></summary>
                </div>
                <div class="passive">
                    <summary></summary>
                </div>
                <div class="passive">
                    <summary></summary>
                </div>
                <div class="passive">
                    <summary></summary>
                </div>
                <div class="passive">
                    <summary></summary>
                </div>
            </div>

#workskin:has(.orpheus[open]) .persona-battle:nth-child(1 of .heal)::after {
content: "Dia"
}

#workskin:has(.orpheus[open]) .persona-battle:nth-child(2 of .attack)::after {
content: "Bash"
}

#workskin:has(.orpheus[open]) .persona-battle:nth-child(3 of .attack)::after {
content: "Agi"
}

That way, the only skills with a hitbox to select are the ones relevant to the Persona.


# PERSONA CUSTOM SKILLS
Skills that have no use in this battle system(like revival skills) are swapped out for ones that do, and possibly completely made up ones, at least in the protagonist choices. 
Example: Black Out (escape this battle, don't gain shuffle time. The whole area over the fight darkens and the fight itself freezes, allowing you to move on as if you never started the battle to begin with)


# ENEMIES
The enemies encountered are based on 1. the current floor (latest `details` opened) and 2. RNG. Each floor has a series of 5 enemies, and there are 4 predetermined configurations that those enemies may appear in(based on the 4-point randomization method).

#workskin:is(*:has(meta:last-of-type[content^='9']) *) .enemyconfig-1 {
display: block;
}

#workskin:is(*:has(meta:last-of-type[content^='f']) *) .enemyconfig-2 {
display: block;
}

The .enemyconfig classes are assigned to a `details` opened near the start of the trip. It's then used to determine enemies via CSS:

#workskin:has(.config-1[open]) .floor2[open] .battle:has(.muttering-tiara-1) {
display: block;
}

There's no need to make enemies appear one after another. All 5 possible battles can be visible at the same time, and the reader can pick as many or as few as they like.


# PARTY MOVES IN BATTLE
Party members have one default moveset, and two more are added after Fuuka joins as navigator, dependent on whether the enemy is weak to their affinity or whether they're weak to the enemy's affinity. When both are true, being weak to the enemy affinity (moveset 3) takes priority.


# TRACKING ENEMY HEALTH
At the end of each `.turn`, count the amount of damage done and show a `details` necessary to progress based on that, classed with the appropriate class. As an example: Two basic attacks means light damage. Two basic attacks and a super effective attack means moderate damage. Two super effective attacks and two basic attacks means heavy damage.

Enemies start with 10HP.
Basic attack: 1 damage
Supereffective attack: 2 damage
All-out attack: 2 damage

2-3 damage: show light-damage `details`
4-5 damage: show moderate-damage `details`
6+ damage: show heavy-damage `details`

.turn:has(.baction:has(.supereffective[open]) ~ .baction:has(.supereffective[open])) .moderate-damage {
    display: block;
}

.battle:has(:is(.light-damage[open] ~ .light-damage[open] ~ .light-damage[open] ~ .light-damage[open] ~ .light-damage[open], 
.light-damage[open] ~ .light-damage[open] ~ .light-damage[open] ~ .moderate-damage[open], 
.light-damage[open] ~ .light-damage[open] ~ .moderate-damage[open] ~ .light-damage[open], 
.light-damage[open] ~ .moderate-damage[open] ~ .light-damage[open] ~ .light-damage[open], 
.moderate-damage[open] ~ .light-damage[open] ~ .light-damage[open] ~ .light-damage[open], 
.light-damage[open] ~ .light-damage[open] ~ .heavy-damage[open], 
.light-damage[open] ~ .heavy-damage[open] ~ .light-damage[open], 
.heavy-damage[open] ~ .light-damage[open] ~ .light-damage[open], 
.moderate-damage[open]) ~ .moderate-damage[open] ~ .light-damage[open], 
.moderate-damage[open] ~ .light-damage[open] ~ .moderate-damage[open], 
.light-damage[open] ~ .moderate-damage[open] ~ .moderate-damage[open], 
.moderate-damage[open] ~ .moderate-damage[open] ~ .moderate-damage[open], 
.moderate-damage[open] ~ .heavy-damage[open], 
.heavy-damage[open] ~ .moderate-damage[open], 
.heavy-damage[open] ~ heavy-damage[open]) .victorymessage {
    display: block;
}

.battle:has(:is(.light-damage[open] ~ .light-damage[open] ~ .light-damage[open] ~ .light-damage[open] ~ .light-damage[open], 
.light-damage[open] ~ .light-damage[open] ~ .light-damage[open] ~ .moderate-damage[open], 
.light-damage[open] ~ .light-damage[open] ~ .moderate-damage[open] ~ .light-damage[open], 
.light-damage[open] ~ .moderate-damage[open] ~ .light-damage[open] ~ .light-damage[open], 
.moderate-damage[open] ~ .light-damage[open] ~ .light-damage[open] ~ .light-damage[open], 
.light-damage[open] ~ .light-damage[open] ~ .heavy-damage[open], 
.light-damage[open] ~ .heavy-damage[open] ~ .light-damage[open], 
.heavy-damage[open] ~ .light-damage[open] ~ .light-damage[open], 
.moderate-damage[open]) ~ .moderate-damage[open] ~ .light-damage[open], 
.moderate-damage[open] ~ .light-damage[open] ~ .moderate-damage[open], 
.light-damage[open] ~ .moderate-damage[open] ~ .moderate-damage[open], 
.moderate-damage[open] ~ .moderate-damage[open] ~ .moderate-damage[open], 
.moderate-damage[open] ~ .heavy-damage[open], 
.heavy-damage[open] ~ .moderate-damage[open], 
.heavy-damage[open] ~ heavy-damage[open]) .victorymessage {
    display: block;
}

In case the reader actively tries to drag out the fight, it will end after fifteen turns by a party member using their theurgy to destroy the enemy. Party members may comment on it afterwards.

.battle:has(.turn-fifteen[open]) .partytheurgy, .battle:has(.turn-fifteen[open]) .victorymessage {
    display: block;
}

:has(.yukari[open]) .partytheurgy .yukaaction ~ p {
    display: none;
}

:has(.junpei[open]):not(:has(.yukari[open])) .partytheurgy .junpeiaction ~ p {
    display: none;
}

:has(.akihiko[open]):not(:has(.junpei[open])):not(:has(.yukari[open])) .partytheurgy .akiaction ~ p {
    display: none;
}

:has(.mitsuru[open]):not(:has(.akihiko[open])):not(:has(.junpei[open])):not(:has(.yukari[open])) .partytheurgy .mitsuaction ~ p {
    display: none;
}

<div class="partytheurgy hidden">
<p class="yukaaction">Yukari's theurgy activates</p>
<p class="junpeiaction">Junpei's theurgy activates</p>
<p class="akiaction">Akihiko's theurgy activates</p>
<p class="mitsuaction">Mitsuru's theurgy activates</p>
</div>

# TRACKING PARTY MEMBER SP
Example: if Yukari used more than 5 skills in a battle, show `.yukasp`, which is a `details` with her complaining about that having been a tough battle. You have to open it to advance to the next battle or the next floor. If 2 .yukasp are open on one floor, .yukabreak is shown, which is a `details` with her asking to take a break. If 5 floors in a row (+) have .yukabreak open, she's out of SP. If you start a battle at that point, you can still fight, but she isn't in the party.

# TRACKING MC SP
Tracking SP is 'easy', because the reader either uses 1 SP in a turn, or 0 SP in a turn. Assuming the MC only has 20 SP to start with, I could get away with 'just' 20 CSS rules.

battle:has(.turn:has(.skill[open]) ~ .turn:has(.skill[open])) .mcsp18 {
display: block;
}

battle:has(.turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open])) .mcsp16,
:has(.mcsp18[open]):has(turn:has(.skill[open]) ~ .turn:has(.skill[open])) .mcsp16 {
display: block;
}

battle:has(.turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open])) .mcsp18,
:has(.mcsp18[open]):has(turn:has(.skill[open]) ~ .turn:has(.skill[open])) .mcsp18 {
display: none;
}

battle:has(.turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open])) .mcsp14,
:has(.mcsp18[open]) battle:has(.turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open])) .mcsp14,
:has(.mcsp16[open]) battle:has(.turn:has(.skill[open]) ~ .turn:has(.skill[open])) .mcsp14 {
display: block;
}

battle:has(.turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open])) .mcsp16,
:has(.mcsp18[open]) battle:has(.turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open]) ~ .turn:has(.skill[open])) .mcsp16,
:has(.mcsp16[open]) battle:has(.turn:has(.skill[open]) ~ .turn:has(.skill[open])) .mcsp16 {
display: none;
}

and so on.


# TRACKING MC HEALTH
This is for within a single battle. I'm going to claim that MC is healed by teammates in-between battles, so I don't have to keep track.
MC starts with 10 HP.

The amount of damage MC takes is also dependent on how many party members he has, and how many of the enemy's attacks are area of effect (targeting MC regardless). But the main aspect is keeping track of whether the damage the MC takes is super effective.

.battle:has(:is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]))) .defeatmessage {
  display: block;
}

That's the base code for the MC losing. I can select how many party members he has with 
:has(.joining :nth-child(1 of [open])):not(:has(.joining :nth-child(2 of [open])))
:has(.joining :nth-child(2 of [open])):not(:has(.joining :nth-child(3 of [open])))
:has(.joining :nth-child(3 of [open]))

and based on the amount of party members and AOE attacks, I just double or triple the hit count needed to down the MC.

Any enemy can have up to 2 active skills, like is the case for Personas in P5X. So that really is no AOE, half AOE, or all AOE. 