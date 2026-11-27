# The Terrain of a Definition: Expanded

An interactive 3D block diagram of 463 definitions of geography printed in the *Journal of Geography*, 1902–2026, sorted into ten schools of thought. Time runs left to right, each ridge is one school, and every pin is one definition you can read, with its citation and DOI link.

This is the expanded edition of [The Terrain of a Definition](https://github.com/edgeoinnovations-resources/terrain-of-a-definition). It adds 93 definitions found in a wider sweep of the Journal for passages that define geography in less direct wording (27 November 2026). Later the same day two ridges were added, "A way of thinking" and "Many geographies," for definitions that name a method or a plurality rather than a subject matter; the 40 pins that moved to them are ringed in white.

**View it:** https://edgeoinnovations-resources.github.io/terrain-of-a-definition-expanded/

## Files

- `index.html` is the whole visualization (Three.js loads from a CDN).
- `data/jog_definition_passages.csv` holds the 1,181 passages the pins were drawn from, with year, author, title, volume, DOI, surrounding text, a coded rhetorical function and a `school` code for every passage that defines. The school code reads the passage as a whole; where one passage holds several definitions its pins may sit on different ridges. The functional readings shown on the page come from the Expanded edition's sheet, [`terrain-of-a-definition-expanded/data/jog_definition_passages.csv`](https://github.com/edgeoinnovations-resources/terrain-of-a-definition-expanded/blob/main/data/jog_definition_passages.csv).

Sorting a passage into a school is an interpretation. The CSV sometimes lists a passage under the article next to the one it came from, so check the DOI before citing.
