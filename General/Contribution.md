# Guidelines

## Understandability

One very important point is understandability. So, please consider the following points:

- prefer long descriptive names instead of short, abbreviated names (variables, files, resources, etc.): `bpmn-activity-modifications-in-xml.js` instead of `act-mod.js`
- comment the source code, so that it is absolutely clear what is done. On a class/file level it is preferred to use JSDoc (we have a [wiki entry](General/PROCEED-JSDoc-Documentation) for that), inside a function normal `//` are preferred
- internal concepts about the program code and structures should be documented in the wiki
- concepts that influence the handling with the programs should be documented at [the public docu website](https://gitlab.com/dBPMS-PROCEED/proceed-documentation-website)

## Naming Convention

- Variables as camelCase with an initial lowercase letter: `const cpuAverage`
- Resources and files containing graphical Content, like .vue files, use PascalCase with an initial uppercase letter: `ProcessEditorView.vue`
- Functionalities and Libraries, usually .js files, in kebap-case: `bpmn-modifications.js`

## Code Conventions

- use Prettier (it has many conventions by default): it should be automatically activated by your IDE. Make sure that you have all necessary plugins installed (see the [Installation and Configuration for Development wiki page](General/Installation-and-Configuration-for-Development))
  - before every _commit_ there is a Prettier run automatically done with husky/git hooks, and it is also checked in the CI pipeline
  - we also have ESLint but it is more for restricting some environment features

## Testing

- try to write test code before you start writing the actual functionality (TDD)
  - we are aware that is is not always easy to do (especially if you have a lot of mocking), so it is sometimes okay to not have everything tested
- we usually use _jest_ for testing
- before every _push_ to the repo, the tests of the Engine and the MS are automatically executed

## Libraries

We try to have a low footprint and an understanding of the underlying code, so:

- if possible, don't introduce new libraries
- don't duplicate code, reuse it

## Errors

[see the wiki page about error handling](General/Error-Handling)