# The Terrain of a Definition: Expanded

An interactive 3D block diagram of 463 definitions of geography printed in the *Journal of Geography*, 1902–2026, sorted into ten schools of thought. Time runs left to right, each ridge is one school, and every pin is one definition you can read, with its citation and DOI link.

This is the expanded edition of [The Terrain of a Definition](https://github.com/edgeoinnovations-resources/terrain-of-a-definition). It adds 93 definitions found in a wider sweep of the Journal for passages that define geography in less direct wording (27 November 2026). Later the same day two ridges were added, "A way of thinking" and "Many geographies," for definitions that name a method or a plurality rather than a subject matter; the 40 pins that moved to them are ringed in white.

**View it:** https://edgeoinnovations-resources.github.io/terrain-of-a-definition-expanded/

Each school also carries the name its tradition goes by in the academic literature (anti-essentialism, chorography, cosmography, environmental determinism, chorology and the spatial tradition, human ecology/possibilism, the Ritterian formula, the man–land tradition, spatial thinking, disciplinary pluralism), shown in the reading panel, the pin tooltip and on hover over the school chips.

## What each definition is doing

On 27 November 2026 every defining passage in the coded sheet was read a second way, following Wittgenstein's advice to ask what a word is used for rather than what it means (*Philosophical Investigations* §§11, 43, 65–67, 421). Each passage was assigned one of eight functional moves — boundary work, curricular gatekeeping, legitimation, chartering a subfield, licensing a method, signaling reform, deflating or refusing, codifying the canon — with a short reading of what the definition is doing and a note on the moment it was written in. On the page:

- **Pins coloured by → What the definition does** recolours the pins by move, with chips to isolate a move.
- Each pin's panel shows its move, the reading, and (folded) the moment.
- **Shocks to the field** draws amber walls at 1904 (AAG), 1915 (NCGT), 1948 (Harvard closes geography), 1957 (Sputnik), 1961 (HSGP), 1983 (*A Nation at Risk*), 1984 (Five Themes) and 1994 (National Standards).
- A move × decade grid in the panel counts all 772 coded passages; selecting a cell isolates that move and jumps to its first pin in that decade.

327 of the 463 pins have a reading; the rest come from passages added on 23–24 November 2026 that the coded sheet does not hold. The readings were made by Claude Science (Anthropic) and are interpretations.

## Files

- `index.html` is the whole visualization (Three.js loads from a CDN).
- `data/jog_definition_passages.csv` holds the 1,181 passages the pins were drawn from, with year, author, title, volume, DOI, surrounding text, a coded rhetorical function, a `school` code for every passage that defines, and (added 27 November 2026) `move_final`, `wittgenstein_analysis`, `temporal_decade` and `contextual_zeitgeist`. The school code reads the passage as a whole; where one passage holds several definitions its pins may sit on different ridges.

Sorting a passage into a school is an interpretation. The CSV sometimes lists a passage under the article next to the one it came from, so check the DOI before citing.
