Welcome to the finmarketpy wiki!
# Initial findings

<link to the latest Travis build of your fork>https://travis-ci.org/anaverageguy2/finmarketpy/builds/484742690

<link to the generated .coafile on https://clbin.com>https://clbin.com/638h0

Status: Green or Red
Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    | FilenameBear, InvalidLinkBear, LineCountBear, LineLengthBear, SpaceConsistencyBear
| .yml  | YAMLLintBear, LineLengthBear
| .md   |MarkdownBear, LineLengthBear
| .rst  |
| .js   |
| .css  |
| .py   | PycodestyleBear
| .java |
| etc   |

Which file types are not supported?

<file extensions from your first build which coala-quickstart ignored>
.in,.bat


Which file types had errors? ...

## Errors

<paste the sections of the build log which shows the types of linting issues>
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/PLANNED_FEATURES.md
|    |++++| /app/PLANNED_FEATURES.md


PLANNED_FEATURES.md
|   3| Whilst•the•finmarketpy,•findatapy•and•chartpy•projects•have•been•going•in•various•forms•for•a•few•years,•we•have•a•large
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (120 > 79)
PLANNED_FEATURES.md
|   4| wishlist•of•features•and•improvements•to•add•(in•addition•to•general•bug•fixes).•If•you•are•looking•to•contribute•to•any
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (120 > 79)
PLANNED_FEATURES.md
|   5| of•these•projects,•any•of•these•features•would•be•a•great•place•to•start.•I've•tried•to•focus•the•new•features•on•areas
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (119 > 79)
PLANNED_FEATURES.md
|   6| which•I•would•find•useful•in•my•market•analysis,•but•of•course•I'm•sure•I've•missed•many•potential•features•here.
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (113 > 79)

and a lot more issues in the code