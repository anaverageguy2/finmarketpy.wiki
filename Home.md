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

If your Travis CI build is 'green', you can not use this repository to do auto-fixing, and so you should skip to the Assessment phase of your task.