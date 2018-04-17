**_NOTE: THIS INFORMATION IS SUBJECT TO CHANGE IN THE NEAR FUTURE AS FINAL IMPLEMENTATION IS CONSOLIDATED_**

# Problems: Inefficiency and Tight Coupling

Currently the Team objects act as the interpreters and storage for all lists - imported from tournament data, built by players, stored on client browsers, or pasted into the squad textboxes - but are constantly parsing and re-parsing lists to and from "plain text" (List Juggler format).  This despite the fact that A)xws-spec JSON is a far more accessible text-based format, and B) the List Juggler format used by Bench is incapable of parsing some fairly common new pilots (especially dual-faction pilots) correctly.  The Team objects also pull multiple duties as they have to parse list data, hold temporary squadrons prior to storing them, and actually record team stats over the course of a game - this is why there are at least three different Team objects instantiated every time the page loads.

There is also the problem of coupling: logically, a team should just contain a list and some statistical or game state info.  The list itself should be responsible for any list conversion, list adjustment, or list rendering (not unit rendering, that's for the units themselves) needed.  Teams should be so lightweight they're almost ethereal, but in practice they are tightly coupled to both page rendering *and* list/ship construction.  This is both bad practice *and* fragile.

# Proposal: a TeamList object

I'd like to insert a new data type between the Team and the Unit levels, called TeamList.  A TeamList would contain:

## Members:
- **listJSON**: the JSON object/string describing the list, in exactly the format we get from Star Wars Clubhouse's tournament files.  This would be the heart of every TeamList, and all operations on a TeamList would first update the listJSON object, and only *then* would other representations of the list be generated or updated.
- **listJuggler**: the human-readable text representation of the list, in the newly-updated List Juggler format that includes the faction and ship info for easier parsing.  This field is read-only, because damn is parsing HR text awful.
- **listShips**: array, list, or dictionary of fully validated, ready-to-play Unit instances generated from the listJSON.  This would only be built on necessity, but caching it from the Squad Builder through the Squad textbox to the actual game could safe us one initialization step, maybe.
- **pointCost**: calculated cost of each ship and all upgrades.  This would actually be a check of our parsing code, as the correct point cost (at least for tournament lists and saved lists) would be saved in the listJSON member already.
- **subLists**: (stretch goal) Array of other TeamLists that compose this TeamList.  Useful for Epic games, if we ever get that far; a player could import one or two existing lists to build out their Epic squadron more quickly.

## Methods:
- **outputJSON**: just print or export the TeamList's internal JSON representation to a string, either for display or to place in the copy/paste buffer.
- **inputJSON**: read in and parse JSON list text from string.  Contains all validation information, so we don't have duplication (as in the current implementation).
- **outputJuggler**: export generated List Juggler human-readable text.  This is analogous to the current toJuggler function, which is called every time the list selection page updates or switches between tournament and local lists.  So it will of course check if the list is "dirty" and only generate a new string if necessary; the current code regenerates the entire list every time it is called, and is called hundreds of times a second at least.
- **inputJuggler**: rather than attempting to validate human-readable lists while ingesting them, as the current code does, this method will construct a JSON object from the string it receives and then pass that object to inputJSON, simplifying the code by about 40%.
- **inputOldJuggler**: a utility function to read and convert older stored lists into the new format; called by inputJuggler as necessary.
- **computeScore**: calculate the list's score based on all equipped and included upgrades and abilities.
- **outputLocal**: wrap listJSON for saving in the client's local storage (basically for backwards compatibility).
- **inputLocal**: unwrap locally stored JSON and parse through inputJSON().
- **toASCII**: functionality used by Teams but really only applicable to a TeamList.
- **toKey**: same; used for wrapping a list for local storage (and for unique identification when deleting).

# Justification

1) The current system is built around human-readable lists.  This causes several problems already mentioned, but my biggest complaint is that it really doesn't make sense from a programming perspective.  We are currently parsing and re-parsing the old-style Juggler lists *every single time* a squad is displayed, edited, created, or loaded.  Which is very often.  It makes far more sense to work with a JSON-compatible object with dictionary attributes, and only convert that to other formats when absolutely necessary.

2) The current system has two slightly different parsing functions with two slightly different sets of bugs and incompatibilities.  Far better to have one path for generating a list that always gets validated in the same way, and then assume the underlying data is valid when generating alternate display formats.

3) The current system is confusing.  A Team object contains A) code for manipulating the page, B) code for parsing squad lists, C) code for displaying rocks (wtf?!), D) code for initializing the positions of each ship in it (also wtf?!), E) game status members, and even F) some game state control code.  This needs to be cleaned up *badly*.  Since the list stuff is mostly self-referential but fairly large, it makes the most sense to break that portion out into a new object type.

# Criticisms

I'd like other contributors to weigh in here, but to me the main criticism of embarking on this update now is that we have very limited dev time and bugs piling up already.  Won't this be a waste of resources for what is essentially a UI function?

Answer: no.  And here's why: we are already seeing a number of bugs caused by the bad parsing code.  Duplicate lists, lists that can't be deleted, lists that don't parse correctly, lists that don't parse *at all*, squads containing wrong ships/cards after they're built, and incorrect point costs for lists with point bonuses are just a *few* of the issues.  We're also starting to run into performance issues (or at least, my dev VM is) and the impact of a large memory footprint.  The inefficient coding of the Team object is one of the main contributors here (the other being the AI planning code).
All of this says to me that we need to get on this now; not least because I don't know if I'll have the hours to contribute as much to this project in 3-6 months, but I do now.

# Alternatives

1) Clean the wound and bandage it.  It might be enough to just consolidate the existing parsing code and move on, but that still leave team.js as a monolithic object that does far too much with far too many other parts of the game.
2) Scrap human-readable text and just deal with JSON.  Pretty much like 1), and it really doesn't help with the issues like how badly-behaved the squadron builder is, or legacy lists.
3) Split team.js into more objects.  Certainly a worthy goal going forward, but I estimate this is too much work right now.

# Summary

Team.js is ugly, hard to debug, inefficient, and just wrong too often now that we've started adding Wave 11 ships (some of whom, like Nym, can fly in different factions with zero changes).  I'd like to make the squadron list handling cleaner, faster, and more modular.  Yay?