sticky pop-up **menu**

- base: skill, item, persona, stats, quest, social link, calendar, system
  - yen count? Could update per chapter, but what about readers reading in full work mode? (Ah wait I can tie yen gain/loss in with the items buttons)
  - party members count!! Possibly, button to 'go to tartarus' activating the party member icons, with any members that are written in as being in the party locked in, and any undetermined characters in your party you can choose to replace
    - in tartarus: CYOA sections - button that periodically appears that you can press for Reaper fight? They're non-canon (because SEES always dies), optional, and static scenes, but it's a good measure of the party's strength at that point in the fic
      - could be a link to a separate chapter that changes in content based on what ID is attached, while the intro and probably deaths get to remain largely the same
        - Tartarus as a whole could be its own chapter where parts keep changing based on the ID you link to
        - you'd need to make that workskin-less-accessible, or at the very least not extremely confusing
  - probably make **skills** and **persona** inactive (that darker blue color and not a <details>) because those would canonically change way too often to keep track of
    - maybe Persona works but the only Persona it ever shows is Orpheus (...and later Thanatos too)
    - or Persona and Skills submenu works but only change per chapter, if I really want to challenge my creativity in coming up with Persona stats and abilities
  - probably don't minic the sub-menu screens, only the functionality
  - I could make the explanatory text pop up for each menu item when :focus-ing them, but... Seems like a lot of effort for very little reward
- item submenu: opens only key items, if there are other 'tabs' they're inactive
- buttons in-fic to 'pick up' items (they won't last to the next chapter but that doesn't matter, whether the reader presses the button or not they're canonically picked up, so I can just put them as default in the next chapter(s), same with yen and stat and persona updates)
- stats: stats
- quest: current protagonist sidequests!!!
- social link: grid of cards using that one workskin card graphic, overlaying the arcana as icon. Clicking on one... I know I can make it a link, but can I make it a <details>? I'd like clicking on it to open a more detailed view of that one card with the others disappearing (card flip transition)
- calendar: I could totally make this work with radio buttons. I wouldn't need to figure out a way to switch month screens if I make sure the month shown on screen is always the current one (which I should do either way). effect is displaying that button's assigned date information to the right of the calendar.
  - if the date is both in a past chapter and noteworthy, add a link displaying as a 'memory' that links back to the written out event. would help returning readers catch up if they don't remember some events
- maybe don't leave out system submenu. maybe add system functionality in the form of picking background music at any time
  - except when in Tartarus (entire Dark Hour if it's possible to section that off subtly). music player dead
    - entering the Dark Hour: Graphic of a clock one second before midnight, and if you click on it, it ticks over to midnight and the graphic collapses into another scene? sectioning off the Dark Hour effectively
  - music player graphic
  - 'loop' checkbox
    - have the reader pick loop or no loop before making the music options clickable, have different audio elements available depending on their choice
  - track how many songs are available the same way as items/yen states
  - have game songs 'autoplay' when reader is navigating through choices
    - make optional
    - when opening the menu move the invisible controls of currently playing music to be over background music picking, so opening that submenu pauses the playing music while also still opening the menu (select: audio active (infinite) and menu open for this rule)
- also possibly in system menu
  - screenreader check
  - reduced motion options
  - check content warnings (entire fic and chapter-specific)
  - hide graphic content
    - separate checkboxes for each kind of graphic content you can hide
  - name input/change
  - no custom background images
    - no images, only image descriptions where relevant
  - turn off work skin entirely
    - 'are you sure?' confirmation button, because if they turn it off accidentally and turn it back on they'd need to configure all the settings again
  - 'send developer feedback' that just links you to the comments
  - tutorial page where you can re-read all tutorials

Actually, on page load (and therefore on refresh), pop up system menu with accessibility/input options- anything that's not been saved in the page ID. (just name input?)(all, if there is no :target active, implying they pressed the regular next chapter button)


Deeply necessary: (immersively styled) graphic TUTORIAL boxes, rather than author's notes that people tend to skip over. Examples:

TUTORIAL
In chapter-by-chapter reading mode, the settings that would be reset by refreshing the page will instead be maintained if you use the above buttons to navigate to the next chapter.

TUTORIAL
If your screen reader is willing to work with pseudoelements, and you're willing to navigate the clunky keyboard, you can make use of the custom name input feature. If not, simply skip to the main content, with the default name input.

TUTORIAL
Refreshing the page resets the name input. When using a custom name, it's recommended to read this fic in Entire Work mode to avoid having to re-enter your name every chapter.

TUTORIAL
Click on the arrow on the left side of your screen to access the menu.

MUSIC 1/3
'Autoplay' will start playing ambient songs as you navigate the page. It's turned off by default. If do you want music, but more direct control over it, you can find your available music in the system menu. 

MUSIC 2/3
Press pause on the music player before navigating to the next or previous song to prevent the songs from overlapping.

MUSIC 3/3
You will unlock more songs throughout the course of the fic. Don't forget to click the buttons displayed at those points to upload them to your music player. 

COMBAT
In combat, you control only your own player character, while other characters act on their own. You will not natively be able to see the enemy status, your own status, or your teammates' status.

YOUR TURN 1/3
When it's your turn in combat, choose between three options: **Attack**, **Item**, or **Persona**.

YOUR TURN 2/3
**Attack:** Attack with your melee weapon.
**Item:** Use a consumable from your inventory.

YOUR TURN 3/3
**Persona:** Summon a Persona from your stock.
Through a Persona, you can use Skills to help your allies or hinder your enemies.

PERSONA
Skills cost 1 SP each. You won't be able to see, yourself, how much SP you have left, but you will notice when you run out. SP refills fully upon sleeping at the dorm, but there are also items that can temporarily boost your SP, if you can find them.

PERSONA 
Over time, your Persona will level up, giving you access to a more advanced skillset and a higher max SP. 

PASSIVE SKILLS
These skills are always active, and therefore not directly usable in combat. You can still hover over them to see what effect they provide.

SHUFFLE TIME
After a successful combat, you'll receive a random card. These cards have various beneficial effects and will take effect immediately upon pick-up. 

FUSION 1/2
In the Velvet Room, you can fuse your gathered Personas into new, more powerful Personas. Talk to Elizabeth for more information on how to fuse. 

FUSION 2/2
Elizabeth has very exacting standards. If you don't fuse the Persona she requests before you leave Tartarus, she won't save any of your Personas gathered today in the Persona Compendium. Don't worry, though, you can always try again later.

COMPENDIUM
Now that you have some Personas registered in the Persona Compendium, you may summon them at will. You'll only need to pay a small tribute in return.

SOCIAL LINKS
Occasionally, you may form a bond of a very special kind. This 'social link' increases the power of your fused Personas, and may come with additional benefits at higher ranks. 

THE REAPER
Run, and pray it does not catch you.


Any non-Makoto interlude chapter(make them chapters not just sections): menu does not appear in that chapter (unless reading in full work mode) 
- music does not autoplay either even if the reader picked that option before
- put an update-menu button of some kind at the very start of the fic and put the update it causes as a default in every chapter after one. Then if it's *not* active, which indicates a reader in full work mode who either hasn't been pressing buttons or refreshed the page, throw up an ERROR in the menu rather than any incorrect data. Still same font as the menus's details list.

Epilogue:
- menu is there (more indication that POV is still (partially) Makoto's)
- when opening the menu, all you get is an ERROR (for entire work readers, selector: :has(#chapter-[epiloguenumber]) AND :has(#chapter-1) AND :has(.last-stat-change) (The Universe added? Full work readers would not get the chance to see the other cards disappear before they see the error, but chapter-by-chapter readers would))

Known issue to figure out: ao3 broke sticky by limiting overflow-y?

State changes:
Make states changes `details` to keep track of open/close state.

Most things are added to the base state after every chapter - if I give the option to pick up a key item in ch2, that will show up in the menu after choosing that option in ch2, but won't need to be carried over to ch3 (it will always be in the menu in ch3). Those are 'canon events'. Character stats also need to be canon.

State changes that are optional are different. If these are selected in a chapter, they should carry over to the next, even when reading chapter-by-chapter.
  - fic-wide graphic content hidden
    - this shouldn't need to be fic-wide, actually, but 'graphic content hidden' per chapter should be saved as a state when going to and coming back from tartarus
  - last played song (to default to in system menu)
    - the 'looping' option doesn't need to be saved, that's not a hardship to re-check, because you'll be in that menu anyway if you want to start the music again
    - this might be too much effort for too little reward
  - autoplay on/off
  - screenreader status
  - consider offering music descriptions for Deaf readers
    - just make this a details under each piece of music rather than a toggled option
  How many possible combinations this would result in depends on the number of songs available.

  Modular Tartarus is its own whole thing.
  The first one or two Tartarus trips are static, but once the tutorial is over, the Tartarus button shows up on every free night and is wholly optional. Link would change based on MC's mood, character development, and what characters can join them.
  The first .consecutive Tartarus link after a :visited Tartarus link should be hidden and replaced by text complaining about being tired, if you try to choose to go to Tartarus. ()

  Rough draft:
  Base Tartarus (starting May - Mitsuru, Yukari, and Junpei - focused)
  Bad mood #bm
  Bloodlust (bored or angry) #bloodlust
  With Akihiko #aki
  With Fuuka (starting June) #fuuka (not necessary, Fuuka will come on every trip after she joins)
  Without Mitsuru (starting June) #nomitsu
  With Aegis (starting July) #aegis
  With Koromaru (starting August) #koro
  With Ken (starting September) #ken
  With Shinjiro (starting September, ending October) #shinji
  Full party (starting September, ending October) #all

  #bm-aki
  #bloodlust-aki
  #bm-fuuka
  #bloodlust-fuuka
  #aki-fuuka
  #bm-aki-fuuka
  #bloodlust-aki-fuuka
  #aki-nomitsu
  #bm-aki-nomitsu
  #bloodlust-aki-nomitsu
  #aki-aegis
  #bm-aki-aegis
  #bloodlust-aki-aegis
  #aki-fuuka-aegis
  #bm-aki-fuuka-aegis
  #bloodlust-aki-fuuka-aegis
  #aki-fuuka-aegis-nomitsu
  ...
  You get the idea. Every time there's a 'go to tartarus' button available, link the relevant components, then make sure the target exists. If it doesn't yet, write the relevant part.
  On a normal trip where the party isn't locked in, the reader is free to choose their party. 

  Let's say I go to Tartarus in a bad mood, with Aegis and Akihiko, without Mitsuru, at the twelfth option. The button links to #12-bm-aki-nomitsu-aegis. The HTML would then be:

  <a name="12-bm-aki-nomitsu-aegis"></a>
  <div class="aki-nomitsu-aegis">This is the reader's choice of party members: in this case they get to choose from Junpei, Yukari, Aegis, and Akihiko.</div>

  <div class="default">This is the full contents of the Tartarus trip. The dialogue within changes based on what `details` were opened in the character selection above, and could be changed by RNG to make Tartarus trips less repetitive.</div>
  <div class="bm hidden">This is the full contents of the Tartarus trip when MC is in a bad mood. The dialogue within changes based on what `details` were opened in the character selection above, and could be changed by RNG to make Tartarus trips less repetitive.</div>
  <div class="bloodlust hidden">This is the full contents of the Tartarus trip when MC is out for blood. The dialogue within changes based on what `details` were opened in the character selection above, and could be changed by RNG to make Tartarus trips less repetitive.</div>
  <a class="T-12 hidden" href="back to the button you came from">Retire for the night</a>

  The relevant CSS would then be:
#workskin [name$="bm-aki-nomitsu-aegis"]:target ~ .aki-nomitsu-aegis {
  display: block;
}

#workskin [name*="bm"]:target ~ .hidden.bm {
  display: block;
}

#workskin [name*="bm"]:target ~ .default, #workskin [name^="bloodlust"]:target ~ .default {
  display: none;
}

#workskin [name^="12"]:target ~ .T-12 {
  display: block;
}

I think, when arriving in the Tartarus chapter... I think it takes the trip number (t12 for example) and shows an action (details) with class .expand_all that corresponds to the trip number. So if trip 12 is in late June, it opens the invisible details of `.fuukanavigator` and `.june`, and uses that later on to determine what to show. I think that's the same, functionally, but more human-readable than packing it all into the trip number in the CSS.

At the end of the chapter, when reading chapter by chapter: fake next chapter buttons to keep the settings save states, of course, but also fake previous chapter buttons that do that same in case the reader wants to glance back real quick.

First of all: see if I can hide the Go to Tartarus link from readers whose browsers and/or screen readers don't process pseudoelements correctly(by making the link text a pseudoelement). (If I can, do and explain to readers.) That thing is not going to be accessible without pseudoelements.

Turn based combat:
- random enemies
  - each floor should have 4+ predetermined combinations of 5 enemies that could appear on that floor. the combinations are randomly generated before being added to the CSS
  - max 5 enemies per floor, they do not respawn that same trip even if you 'teleport'
- shuffle time
  - winning battles gives a predetermined reward based on the enemy
    - if a reward would give a persona, but reader already has that persona registered, they get money instead
    - money is used (only in that same Tartarus trip) to summon Personas to fuse. The amount is not communicated back to the main story or saved over multiple trips.
      - if I'm willing to make sure the shuffle times are all siblings and all have the same path to the money descendant, I could get more specific with amounts gathered. based on the number of sibling details open, Elizabeth could parrot the number back to you (finite only because you stop getting any money rewards after the number reaches 10,000)
        - when you finish a floor (stairs or teleporter) the details you open logs the amount of money you gained on that floor, and then I can select siblings even between chapters? probably. chapterclass > .finalmoney
        - increments of 500? that's only 20 css rules and 20 matching html spans for Elizabeth to parrot it back to you
      - each persona summoning costs 1,000 yen
        - personas you gather and fuse in the velvet room are not the same as what you use in Tartarus. You can't pick up a Persona from shuffle time and start fighting with it
          - whenever you enter Tartarus after the first assignment, you get to pick a(ny) persona(s) of choice to add to your stock, for free. This is to fight with on that trip, specifically, and you can't use it for fusion.
            - your stock is 1 + number-of-finished-assignments
              - your stock is to fight with. you can hold an infinite amount of Personas for fusion purposes
                - you should be able to view the list of personas collected that trip while in Tartarus 
          - could I change this? (yes, but I'd have to keep track of how full the stock is throughout the tartarus trip, and figure out a way for the reader to release the Personas they took with them at the start of Tartarus to make room)
            - or I do an infinite stock for fighting, too, but you don't get to pick which Personas you get in your stock at the start of a trip 
            - could I mix the stocks to be the same stock, if I just put the Velvet Room in the same chapter? it's not actually infinite, since there's only a limited number of Personas collectable in this fic
              - the stock (persona submenu) holds all possible `persona` details, but they're hidden unless you have the has-[persona name] details open, which you would open by picking up that persona. That way I don't have to construct the list, I just have to show different parts of it.
            - keeping track doesn't have to be hard if I can make the open details siblings. n sibling details open in the Persona menu, picking up n+1 persona gives the message that your stock is full, hides the rest of the screen, and shows you the list(including the one you're trying to pick) and prompts you to remove 1. When you click one to close the details, there are no longer n+1 details open, so the full-stock message goes away and you can see the rest of the screen again.
              - no, those details wouldn't be open in the persona menu, necessarily. You pick them up from the velvet room or from shuffle time. would probably be too tough to make them siblings.
      - you can only summon Personas once you've completed the assignment in which they were used, therefore registering them, and slept a night or more on it. You can't use them in the same trip you register them
        - I could make it work otherwise with extra effort, but I don't care enough to. this seems fair to me
        - yen rewards won't show up before you complete the first assignment (because you can't use any of the money)
      - you do enter Tartarus with a fixed (but low) amount of money every time. 1000 yen? enough to summon one persona if you've previously registered it
  - card graphic?
- compendium
  - Elizabeth gives the reader an assignment whenever they enter the velvet room (in order, based on what assignment was completed last)
    - pick fusions for the assignments
      - and their skills (could be custom)(should be custom, no revival or other things that will be useless in this battle system)(the explicitly fused assignment Personas can have predetermined inherited skills)
        - skills don't have to be visible while fusing, since there's no user choice involved in picking them
    - when completing a fusion assignment, all Personas involved will be registered in the compendium and can be summoned for money while in Tartarus or in the Velvet Room
      - the Velvet Room chapter needs to be in the Tartarus chapter to make this possible
  - all your assignment (fused) personas, and all of your allies' Personas, level up several levels after every full moon (canonically they're gradually leveling up, but this way I only have to keep track of the month rather than an ever-rising number) (it's all for show, anyway, since the enemies don't get harder over time, at least at this point in development)
- graphic effects
  - ?
- custom moves (with graphic support)
  - black out
- figure out if and how the planned confidant perks will interact with this battle system
  - Play Dead means that you mechanically cannot lose - if you get knocked out, either your friends finish the job or, if they're forced to scatter, you just wake up later
    - when you genuinely get knocked out and Play Dead activates, it's a mysterious[Elizabeth's] voice that wakes you up, encouraging you and saying it's not yet your time
    - getting knocked out still means no shuffle time, though, and you get transported to the Tartarus lobby without any of the loot on that floor registering
- predetermined movesets for every party member
  - determine special movesets for bosses with gimmicks to them
  - after determining movesets and determining which moveset would count for which enemy, I can calculate exactly how much health the enemy would lose based on who is in the party, not accounting for the reader input choices
  - no 1-mores, just automatic all out attacks when a character would get 1-more
- all out attacks
  - if a weakness is hit, once per turn, do an extra 2x the normal damage (and display a message that an all out attack was used)
  - but not when MC is the only one in the party, or ailed/down with only one other party member standing
- If MC is low health, one of his party members will heal him if possible, but he has to be so low health that- no actually, they won't heal him unless Fuuka tells them he's dangerously low on health, and even Fuuka can't always tell, because if the enemy hits with an affinity he's weak to he might go from middling health to knocked out
- only MC can get ailed or 'knocked out'
  - pre-Solo Incident, 'knocked out' has him still awake and somewhat aware but unable to bring himself to get back up
  - code: whenever a party member deviates from their moveset to heal or cure MC, they're locked into attacking next turn
    - whenever Fuuka tells the party to heal MC: Yukari will do it if she's in the party, else Ken will do it, else Akihiko will do it, if there are no healers nothing happens
    - whenever MC is ailed: Yukari will cure him, if no Yukari and no cure items the ailment will go away after 4 turns
      - no healing items in play - I can't figure out how to make that work reasonably, and I don't feel a strong need to
  - figure out if I'm smart enough to allow enemies to get ailed
    - if not, don't give the characters ailment skills or items
  - what's the point in MC having healing skills then?? figure this out 
    - (or: have Makoto think exactly that same thought throughout the fic.)
    - healing himself, obviously
- there are no revival items in play, though they exist and are used in lore
  - dwi
- SP. there will be SP tracking.
  - again MC only, the party members will make sure they don't run out of SP themselves
  - amount of skills open per battle... how to most efficiently count that?
  - could add it to the end of the :target link and select it in the next battle with `[name$="SP30"]` (which selects any anchor that has that at the end, so I could use different anchors to keep the other save states, still)
  - if you have an SP recovery item in your inventory (chosen at the start of the trip) it's used automatically, you just have some more SP to spend, since you can't save it for another trip anyway
  - you should be able to ask Fuuka (after she joins) where your SP is at. She may not give you an exact number (a reader wouldn't know what to do with an exact number) but she'll give you a good idea and alert you if it's dangerously low.
  - health isn't preserved between battles like SP is probably
- teleporter???
  - the teleporting action (as well as moving up a floor) should be jarring and disruptive as if refreshing the page. but do not refresh the page
    - text disappears 1-2 seconds before the new text appears, like it's loading
- when a reader is reading in entire work mode, they don't see the link that leads to the tartarus chapter, but instead a link that only has the anchor (so their page doesn't refresh at any point)
  - doesn't work if I put Tartarus in another work
- can I code buffs to matter?
- should figure out exactly how much Guarding reduces damage, and how to code that
- need to figure out enemy health tracking in detail
  - should be able to ask Fuuka how close the enemy is to dying, too
    - should be able to ask Fuuka to tell you the enemy weaknesses and skills, but it takes the rest of your turn
- some occasional enemies have, instead of 4 movesets, 3 regular movesets and 1 moveset where they start the fight ailed (fear, confusion, or rage)
- skills are selectable in the battle based on which Persona is active (empty, hidden skill slots overlapping, add a size and `content` label to the skill slots with the appropriate classes for the reader to pick from)
- maybe at this point just warn users of older screen readers to stay away from the turn based combat entirely, with how much I seem to need to use pseudoelements without being able to use fallbacks because there is no appropriate default. They're not missing out on plot relevant information. 
  - better: make the text of the Tartarus links pseudoelements, with no text in the links themselves. if they're not focusable without content in them, that would naturally filter out those screen readers and browsers that can't read pseudo elements.


Tracking MC health
This is for within a single battle. I'm going to claim that MC is healed by teammates in-between battles, so I don't have to keep track.

First, I have to figure out how enemies target allies. Random would be nice, but I don't have that luxury. I can track how many members are in the party and deal damage to MC every [party number] turns?

:has(.joining :nth-child(1 of [open])):not(:has(.joining :nth-child(2 of [open]))) .battle:is(.turn-two, .turn-four, .turn-six, .turn-eight, .turn-ten, .turn-twelve, turn-fourteen) 
:has(.joining :nth-child(2 of [open])):not(:has(.joining :nth-child(3 of [open]))) .battle:is(.turn-three, .turn-six, .turn-nine, .turn-twelve, .turn-fifteen) 
:has(.joining :nth-child(3 of [open])) battle:is(.turn-four, .turn-eight, .turn-twelve)
:not(:has(.joining [open])) .turn

With these selectors, with only normal damage, MC would never get defeated as long as there is anyone else in the party (because on turn 15, the battle ends regardless). But there is also super effective damage to account for.

:is(personas of a single affinity[open]) battle:is(enemy list of the same single affinity) .enemy-turn details.super-effective {
  display: block;
}

.battle:has(:is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]))) .defeatmessage {
  display: block;
}

But the above only works when Makoto's the only one being targeted. Or when a shadow only has AOE attacks. I'm forgetting to account for AOE attacks...

I can double and triple and quadruple the length to account for extra party members, very simply, but that wouldn't account for the AOE attacks either.

I guess I should get a list of enemies who do AOE attacks and use those as a selector. so: the default no-AOE doesn't specify any enemies, the following code is relying on specificity to work.

One extra party member, half of enemy attacks are AOE, so four more hits added before downed:
:has(.joining :nth-child(1 of [open])):not(:has(.joining :nth-child(2 of [open]))) .battle:has(list of enemies who have 50% aoe attacks):has(:is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]), :has(.guard[open]) .enemy-turn .super-effective[open]))) .defeatmessage {
  display: block;
} 

Two extra party members, half of enemy attacks are AOE, so double hits before downed:
:has(.joining :nth-child(2 of [open])):not(:has(.joining :nth-child(3 of [open]))) .battle:has(list of enemies who have 50% aoe attacks):has(:is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]))) .defeatmessage {
  display: block;
} 

Three extra party members, half of enemy attacks are AOE, so triple hits before downed:
:has(.joining :nth-child(2 of [open])):not(:has(.joining :nth-child(3 of [open]))) .battle:has(list of enemies who have 50% aoe attacks):has(:is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])), :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])), :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]))) .defeatmessage {
  display: block;
} 

All attacks are AOE, so it's the same as when Makoto is the only one in the party (10HP):
.battle:has(list of enemies who have all aoe attacks):has(:is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open])) ~ :is(.turn:has(.enemy-turn .super-effective[open]):not(:has(.guard[open])), .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]) ~ .turn:has(:is(.enemy-turn .attack[open]):has(.guard[open]) .enemy-turn .super-effective[open]))) .defeatmessage {
  display: block;
} 

It's crowded and illegible, but I think this should work.

So now what do I do about healing...?

Copy the above rules and add :has(.heal[open]), and then a bunch of extra hit points? That seems like it would work, but I don't like that at all. That doesn't work well for multiple heals in one battle, either, making a new 5 of these rules for every iteration. 

.turn:has(.heal[open])... maybe it resets the battle damage fully? But I've spent all this time figuring out how to make the order of actions not matter, and now I can't figure out how to make it matter again without breaking everything else.

Maybe it works more like, you take no damage when you would otherwise take damage, the next 3 times? But that's just going back to the exact same pile of rules that I'm trying to avoid having to copy.

