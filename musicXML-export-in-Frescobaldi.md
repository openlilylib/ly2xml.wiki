# Project overview
In October 2013 the development of a musicXML-export function internal to Frescobaldi was started. The initial idea came from this repo, and was to use Frescobaldi's representation of the lilypond source code and convert that into a XML-structure. The hope is that this project can constitute a catalyst for the overall ly2xml-project and that some parts of it may be contributive to the development of a LilyPond function. 

The script can roughly be divided into three different parts:

1. The source code is parsed with the help of Frescobaldi's internal representation.
1. The score is represented in an object/list structure where different variables etc are ordered in their right place in the score.
1. This structure is looped part for part, bar for bar and a XML-tree is built, which is finally written to a file. 

## Development thoughts and ideas
As a first aim Frescobaldi should be able to handle a workflow were a piece of music is imported to LilyPond source, the source is manipulated musically and then finally the source is exported (back) to MusicXML. This way LilyPond (through Frescobaldi) could be used an integrated part in a score creation process using several different applications were LilyPond needn't be the final destination.
A side-effect of reaching this goal could be mentioned; Frescobaldi could be used as a text-based MusicXML creator. It would be much easier to write a piece of music using the LilyPond syntax than to write the XML-structure directly.

Export of a LilyPond score to musicXML can either contain the pure musical content
or additionally the complete layout information, trying to preserve as much as possible
from LilyPond's superior output.  
The latter is much more complicated, therefore development concentrates on the content,
inclusion of layout elements isn't intended at this point.

## Current limitations
currently the PipeSymbol (|) is needed to get a barline in the MusicXML although the bar checks are non-obligatory in LilyPond.

# Development progress
Some musical elements only require a simple conversion to be supported by the export function, while others require more complex implementation. To get an understanding of the level of difficulty and the time required to implement the elements not already supported by the export function a three-point scale is used (simple, medium, difficult).
## File structures
LilyPond source code can be structured in many different ways, these are supported by the export function:
* Basic ly-snippet with just ly-music in curly brackets
* Score and Staff structure with ly-music in new Staff context.
* Score and Staff structure with ly-music in separate variables as the output from musicxml2ly.
* Simple variables with incomplete bars (e g global = { \time 3/4 } ).

**To-do:**
* Handle include files
* More complex variables with incomplete bars.
* Staffs with multiple voices.

## Basic notation elements
The following elements are supported, although not fully tested:
* Pitches in both absolute and relative mode.
* Durations including dotted durations and tuplets

**To-do:**
* Articulations and slurs [simple]
* Piano staff [medium]
* Dynamics [simple]
* Lyrics [medium]

## Advanced notation elements
The following elements are supported, although not fully tested:

**To-do:**

# Performed tests
Tests carried out to try out the ability of the export function.

## Ongoing tests
Scores designed to give an immediate overview of the current status of the export function:

### Export Demo (simple)
textfiles: 
[original ly-file](https://github.com/openlilylib/ly2xml/blob/master/test-files/export-demo.ly) | [exported XML-file](https://github.com/openlilylib/ly2xml/blob/master/test-files/export-demo-exp.xml) | [re-imported ly-file (musicxml2ly)](https://github.com/openlilylib/ly2xml/blob/master/test-files/export-demo-exp-1.ly)

images:
[original](https://github.com/openlilylib/ly2xml/blob/master/test-files/export-demo.png) | [re-imported (musicxml2ly)](https://github.com/openlilylib/ly2xml/blob/master/test-files/export-demo-exp-1.png) | [re-imported (MuseScore) ](https://github.com/openlilylib/ly2xml/blob/master/test-files/export-demo-exp-mscz-1.png)

### Sarabande (Bach)
textfiles: 
[original ly-file](https://github.com/openlilylib/ly2xml/blob/master/test-files/bach-sarabande.ly) | [exported XML-file](https://github.com/openlilylib/ly2xml/blob/master/test-files/bach-sarabande-exp.xml) | [re-imported ly-file (musicxml2ly)](https://github.com/openlilylib/ly2xml/blob/master/test-files/bach-sarabande-exp.ly)

images:
[original](https://github.com/openlilylib/ly2xml/blob/master/test-files/bach-sarabande.png) | [re-imported (musicxml2ly)](https://github.com/openlilylib/ly2xml/blob/master/test-files/bach-sarabande-exp-1-page1.png) | re-imported (MuseScore) 

_Slightly restructured source file_

textfiles: 
[original ly-file](https://github.com/openlilylib/ly2xml/blob/master/test-files/bach-sarabande-restruct.ly) | [exported XML-file](https://github.com/openlilylib/ly2xml/blob/master/test-files/bach-sarabande-restruct.xml) | [re-imported ly-file (musicxml2ly)](https://github.com/openlilylib/ly2xml/blob/master/test-files/bach-sarabande-restruct-exp.ly)

images:
[original](https://github.com/openlilylib/ly2xml/blob/master/test-files/bach-sarabande-restruct.png) | [re-imported (musicxml2ly)](https://github.com/openlilylib/ly2xml/blob/master/test-files/bach-sarabande-restruct-exp.png) | re-imported (MuseScore) 

### LilyPond Demo
textfiles: 
[original ly-file](https://github.com/openlilylib/ly2xml/blob/master/test-files/lilypond-demo.ly) | exported XML-file | re-imported ly-file (musicxml2ly)

images:
original | re-imported (musicxml2ly) | re-imported (MuseScore) 

### Export Demo (advanced)
textfiles: 
original ly-file | exported XML-file | re-imported ly-file (musicxml2ly)

images:
original | re-imported (musicxml2ly) | re-imported (MuseScore) 

## MusicXML test suite
The XML-files in [LilyPond's unofficial MusicXML test suite](http://www.lilypond.org/doc/v2.17/input/regression/musicxml/collated-files.html) are imported with musicxml2ly and then exported to test the functionality of the script. If the output is without errors, the test case is added to the list below:
* 01a-Pitches-Pitches.xml
* 01b-Pitches-Intervals.xml
* 02a-Rests-Durations.xml
* 03a-Rhythm-Durations.xml

## Other tests

# Issues
Reported problems not yet fixed.