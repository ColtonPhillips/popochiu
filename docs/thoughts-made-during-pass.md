# TODO: I NEED TO COME BACK AND DO A DIALOG PASS: DIALOGUE IS USED FOR CONVERSATIONAL SPEECH EVEN IN AMERICAN ENGLISH

# Docs Pass Notes

## `src\getting-started\what-is-popochiu.md`

I started working on the pass on the docs I mentioned.

### Dead link: Buggy Adventure

- I discovered a dead link to the source code for [Buggy Adventure](https://agar3s.itch.io/unsolvedmysteries). The game also seems to be unlisted.
- Broken link: <https://github.com/TalesOfUnsolvedMysteries/game_client>
- Organization repositories: <https://github.com/orgs/TalesOfUnsolvedMysteries/repositories>
- To me it looks like they hid the source code so they could sell the game on itch.io, but maybe abandoned the project.
- I will skip over this since it's not relevant to my PR. Does it bother people if I post this here and make issues later when I am in the mood?
- **Edit:** I'll probably detect other dead links, so maybe I'll just keep them local until I complete the PR.

### Idea: Game showcase

- It could be cool to have a more fleshed-out, dedicated example section (screenshots, links) of games, like you see on PowerQuest or the Explore tab on the AGS website.
- Maybe a long-term goal. First we need to make it the best engine in the world 💪

## `src\getting-started\installing-popochiu.md`

- Installation steps are slightly out of date (e.g. the create new project button).
- "Main Dock at the right": for me it was on the left, IIRC.

## `src\getting-started\understanding-popochiu\popochiu-editor-atlas.md`

- References the dock being on the right side. That wasn't true for me.
- Maybe here or nearby hear the Project settings should be shouted out? I didn't even know that project settings were added alongside the plugin.
- The Tools tab is missing from the screenshot.
- The screenshots are numbered, but no text indicates what the numbers mean.
- "Drawing Popochiu objects": is that really what happens? Maybe it's really meant to say something more like "drawing collision layers, aligning walk-to points". Not too confusing, but a bit confusing.
- Minor feedback: the page starts using buzzwords that are not yet introduced, like "baseline". Maybe unavoidable.
    - It would not be as bad if the links didn't take you to TODO pages.
    - Maybe the "How to read this atlas" part should be above the glossary as a pre-warning.

## `src\getting-started\understanding-popochiu\understanding-game-objects.md`

- Characters can be linked into a room -> what does that mean exactly? Just placed into the room? or is linking a specific thing? Basically what does it mean to be and not be linked into a room.
- Hotspot is "Usually drawn with a polygon." <- does a hotspot have any meaning without one? it has a polygon by default. Also, walkable areas are drawn with a polygon, but that is not mentioned, ya know?
- "An invisible or visible area": hotspots are strictly invisible? Maybe this could be phrased in a different way. I understand what it's getting at, but it feels a bit inaccurate.

## `src\getting-started\tutorials.md`

- This file has inconsistent use of what parts of popochiu are to be "Proper Nouns" and which are "lower case"
- A significant warning sign for these video tutorials is in order. I find them useful, but I know i have to put them through a significant translation layer for modern popochiu

## `src\getting-started\example-resources.md`

- Page lacks a header
- "so that you don't need to clean the stage from unwanted stuff." <- I think I understand what this is saying, but don't think its clear.
- "The game contains the latest working version of Popochiu." this is no longer true. Either it has to be updated with releases or maybe this needs to change.

## `src\your-first-adventure\introduction.md`

- mentions example game assets pack which is not yet complete
- Links to tutorials section for more advanced sections, but in reality it doesn't have much links to advanced concepts

## `src\your-first-adventure\game-setup\game-setup.md`

- Image has #'d circles that are not defined, relics of older documentation, i think.
    - Edit: Oh I see that you the following page refers to it. Hmm. Why not repeat the image on this page to easily reference it.
- Should this hint or link to how you can edit these choices at a later date? It might be nice for encouraging experimentation. If you choose 9 Verb can you change your mind later?
    - Though it does a good job of explaining game resolution on next page

## `src\your-first-adventure\game-setup\set-game-resolution.md`

- Refers to #s that are not on the same page.
- "a bunch of project settings that are better kept coherent" Not sure what that refers to but i think i get the gist
- feedback: since pixel games are also "2D" maybe High Res is a better name for it.

## `src\your-first-adventure\game-setup\select-game-gui.md`

- Referencing image on another page, just not a fan of that choice
- "getting its final form with Monkey Island 2: LeChuck's Revenge" Is it? Day of the tentacle arrived on the scene 2 years later for e.g. - not that vital tho.
- A page like this could maybe use screenshots of sample game with each selection to compare.
- "You can change your mind and apply a different template later"- is this documented? , looks like its the setup button that does this. It could be more explicitly stated!

## `src\your-first-adventure\characters\create-characters.md`

- Screenshots are out of date.
    - Create Character button is technically correct but it's really a "plus" icon now
- "This is the machine name", bit of an odd phrasing but I know what it means.
- *** "The GUI template we selected shows the dialog lines as a caption at the bottom of the screen, but other ones show the dialog lines somewhere above the character's head. We are going to see how to position the text for those interfaces that use the over-head dialogs style."
    - "we selected" - The Your First Adventure section of the documentation did not actually prescribe a particular game setup template
    - Does this mean that the Dialog Position is just ignored for some gui selections?
- "Since the engine doesn't know how high your sprite is (see "Under the hood" note below), that's for you to decide.?" - feels a bit awkward. Could maybe be appended to the previous sentence. Without context it kinda feels like "wait why is this talking about sprite height" ?
- dialog position gizmo screenshot is out of date.
- "The baseline of the text will always match the vertical position identified by the gizmo, so the text will be rendered vertically right above that point." As a first time reader I did my best to understand the under the hood section, and I probably do understand it okay enough, but a picture or two says 1000-2000 words and would make it much more clear!

## `src\your-first-adventure\characters\add-another-character.md`

- Incredibly minor, but it might be nice to give an example of how since hes sitting down the baseline would be on his cheeks instead of his toes!

## `src\your-first-adventure\characters\select-the-main-character.md`

- Here it occurs to me that giving numbers on screenshots is harder to maintain because what if more details are needed in between 11 and 12 for e.g.
- Screenshot out of date.
- A bit minor but should this be titled "Select the player character" to match the engine verbiage
- Or really its "player controlled character since this is now "day of the tentacle-ified"

## `src\your-first-adventure\rooms-and-interactions\create-the-first-room.md`

- "click the Create room button" no longer correct, it is a + icon now.
    - out of date screenshot as well
- "This allows us to set the newly created room as the main scene of the Godot project" I don't see this check box that is mentioned but perhaps it was visible for the first room that was created! I'm not sure!
- Some of the YFA text is wishy washy on if they expect folks to follow along, and some is more assertive "do this" vs "if you like, do this" "name it whatever you want!" "make sure to name it *"
- "They can range from a small collectable item all the way to location backgrounds." I think this is phrased oddly
- "They can range from a small collectable item all the way to location backgrounds." oddly phrased..
- "By this time you should be able to figure out what to do" I think this kind of language should be used sparingly to reduce noise to signal ratio.
- "We are going to use this background from the example game."
    - There is a concept known as the principle of locality. I think that we should link to this background right before it asks you to use it, or in *both* places
- Teaching you how to lock the position of the bg might be helpful here

## `src\your-first-adventure\rooms-and-interactions\add-a-walkable-area.md`

- More issues with copy text referring to buttons no longer existing and now + icon
- "In the popup window, just name your new walkable area "Floor" (or whatever you find descriptive enough)." you can be more assertive than that!
- I think the instructions on how to edit polygons is super out of date for walkable areas.
- The details of how a walkable area works are a bit out of date or unsaid. E.g. what is your active walkable area. Two walkable areas confused the hell out of me. Not immediately clear how to set one as the active one.

## `src\your-first-adventure\rooms-and-interactions\add-a-hotspot.md`

- "By means of its script, it can react to events like mouse clicks. That's exactly what we're going to do." That's almost the sole purpose of a mouse click, so odd phrasing.
- More out of date screenshots and call to actions
- More non assertive language i dont like personally (or whatever you find descriptive enough)
- "This is what Popochiu automatically does when you name your prop" since this is the case, in the previous section, the language should be more "affirmative" to name the bg Background. Also idea, what if Foreground has an opposite effect! :3
- "you can set the baseline and the hotspot's Walk to point" nitpick, missing reference to Look At Point
- Actually this whole section lacks a look at point reference
- "When you click on a hotspot, you'll get a message that you can't yet interact with it." maybe should mention that you'll walk to it! We just did that ! :)

## `src\your-first-adventure\rooms-and-interactions\script-your-first-interaction.md`

- "If you ran the game, you may have seen that" A bit late to think of this, but I'm now wondering if the docs are written in mixed past and present tense? My strong preference is to keep everything in present tense that can be kept there
- More out of date gui images
- "based on commented templates" if I had a box to click on to remove the example code and just leaves empty functions with "pass" or "command fallback" i would click it :)
- I won't bother verifying if the template script logic is still accurate. im focussing on english grammar
- "These last two lines make sure the character finally looks towards the window and says its line." the docs have not introduced the look at method afaik yet
    - Well it does at the end of the document. Maybe this is sufficent, I'm not really sure. I'm not sure if it is 100% intuitive, but probably at least 80% intuitive lol.

## `src\your-first-adventure\rooms-and-interactions\add-a-prop.md`

- So far nothing mentioned of auto-shape button, maybe that is coming up
- Missing reference to "look-at point"
- no mention of obstacle polygon
- "The assignment of the true value happens only when the prop is created, as soon as you start the game." Personally am curious if this value is restored if a player leaves the room. havent got that far yet.

- "You may be asking yourself if the name of the variable has to be exactly that one. That's not the case: this property is completely custom and Popochiu doesn't care about its name, or even its value. It doesn't even want you to use it." I think this can be said in fewer words.
    - I wonder what total responsibility or need this docs has to teach the very basics of programming. I think it's probably more than i would naturally put as a seasoned coder. So  I'll leave it
    - Linking to a basic gdscript tutorial would probably be good practice like hey, we cant teach you everything, post in our faqs channel and go do this primer first

## `src\your-first-adventure\inventory\add-an-inventory-item.md`

- `await C.player.say("Better picking them up, before I trip over it!")` I shant change this since it wont match the game sample, but wrong.
- out of date click on the **Create Inventory Item**
- "They have no interaction polygons or similar shapes because representing them in an interactive grid of sorts is the responsibility of the GUI.  " this is oddly phrased...
- "Save it into your project, in the game/inventory_items/<your inventory item name>/inv_toy_car.png folder, and rename it as you see fit." why offer to rename it? I guess it doesnt hurt to say but not relevant.

## `src\your-first-adventure\inventory\use-inventory-items.md`

- "one more common task" too many one more things in this. just say "One common task"
- "D.PopsyHouseChat.turn_off_options(["AskBored"])"
    - This section is referring to turning off dialog options. This has not been introduced yet!!!

## `src\your-first-adventure\dialogues\script-your-first-dialogue.md`

- heavily alluded to, it'd be good to explicitely state that dialog trees are globally accessbile
- Distinction between visible and disabled is not that clear.
- "It may be useless to say at this point, but keep your option IDs meaningful and "talking" (no pun intended)" what do they mean here?
- "When the dialog starts, we only have one option (plus the exit line to stop the dialog)." This was not mentioned! its not there by default!
    - Edit there is a "Bye" not referred to as exit so i was confused
