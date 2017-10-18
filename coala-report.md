
# Initial findings

https://travis-ci.org/soumya-ranjan7/Deep-Learning-Papers-Reading-Roadmap/builds/289677463

https://clbin.com/X6iBl

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    | FilenameBear, InvalidLinkBear, coalaBear
| .yml  | YAMLLintBear,LineLengthBear
| .md   | LineLengthBear, MarkdownBear
| .rst  |
| .js   |
| .css  |
| .py   | PycodestyleBear
| .java |
| etc   |

Which file types are not supported?

The repository selected by me did not contain any file types which were not supported by coala.

Which file types had errors? ...

.yml 
.md 
.py 

#Errors

Some of the errors are listed below

.travis.yml
|   9| ••••cat•.coafile•|•curl•-F•'clbin=<-'•https://clbin.com•2>/dev/null;
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://clbin.com (HTTP Error: 404)

README.md
|  69| **[15]**•Srivastava,•Nitish,•et•al.•"**Dropout:•a•simple•way•to•prevent•neural•networks•from•overfitting**."•Journal•of•Machine•Learning•Research•15.1•(2014):•1929-1958.•[[pdf]](http://www.jmlr.org/papers/volume15/srivastava14a.old/source/srivastava14a.pdf)•:star::star::star:
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to http://www.jmlr.org/papers/volume15/srivastava14a.old/source/srivastava14a.pdf (HTTP Error: 404)

README.md
| 244| **[1]**•Farhadi,Ali,etal.•"**Every•picture•tells•a•story:•Generating•sentences•from•images**".•In•Computer•VisionECCV•2010.•Springer•Berlin•Heidelberg:15-29,•2010.•[[pdf]](https://www.cs.cmu.edu/~afarhadi/papers/sentence.pdf)•:star::star::star:
|    | [MAJOR] InvalidLinkBear:
|    | Broken link - unable to connect to https://www.cs.cmu.edu/~afarhadi/papers/sentence.pdf
Executing section yaml...
Executing section markdown...
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.

README.md
|   3| >If•you•are•a•newcomer•to•the•Deep•Learning•area,•the•first•question•you•may•have•is•"Which•paper•should•I•start•reading•from?"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (127 > 79)

download.py
|  25| ••••••••»   f.write(response.content)
|    | [NORMAL] PycodestyleBear (E101):
|    | E101 indentation contains mixed spaces and tabs'

download.py
|  21| def•download_pdf(link,•location,•name):
|    | [NORMAL] PycodestyleBear (E302):
|    | E302 expected 2 blank lines, found 1'

download.py
|  31| ••••••••print("•".join(("can't•download",•link,•"due•to•connection•timeout!"))•)
|    | [NORMAL] PycodestyleBear (E501):
|    | E501 line too long (80 > 79 characters)'
