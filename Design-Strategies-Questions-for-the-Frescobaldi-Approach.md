*(Urs Liska)*

When Peter Bjuhr started an attempt to tackle MusicXML export from LilyPond through Frescobaldi,
I reviewed the original [Requirements collection]
(https://github.com/openlilylib/ly2xml/wiki/Requirements-and-development-ideas).
IMO one basic issue to consider is that there isn't a direct way from a LilyPond input file to a printed
PDF or a MusicXML file. There are many steps that LilyPond performs during parsing and preprocessing, e.g.
substituting variables, transposing, unfolding repeats, applying music functions up to engravers listening
to music events and modifying the music. Just think of the extreme case of a whole algorithmic
composition stuffed into Scheme code in LilyPond input files.  
Trying to get all this by interpreting the input files (with a Python script) would actually mean
**reimplementing everything LilyPond's parser does already**. And keeping the script in sync with LilyPond's
parser development.  
I really think what is needed is a shared approach, letting LilyPond itself do as much work as possible
and use external tools for managing, merging and finishing everything.

In this document I will try to lay out my thoughts on a potentially promising design strategy.
It is full of open questions but I hope it may serve as a more concrete starting point than
the other document.

### Relationship between LilyPond and Python processing

### Where to hook into LilyPond process

### How to integrate in Frescobaldi

### How to integrate in LilyPond later