## Contributor License Agreement

Before you are able to deliver Pull Requests, you must accept the [Contributor License Agreement](https://cla-assistant.io/PROCEED-Labs/proceed).

## Code Understandability

One very important point is understandability of the source code. So, please consider the following points:

- prefer long descriptive names instead of short, abbreviated names (variables, files, resources, etc.): `bpmn-activity-modifications-in-xml.js` instead of `act-mod.js`
- comment the source code, so that it is absolutely clear what is done. 
  - on a class/file level it is preferred [to use JSDoc `/** ... */`](PROCEED-JSDoc-Documentation)
  - inside a function use `//`
- overarching, internal concepts about the program code and structures should be documented in the wiki
- concepts that influence the (graphical) interaction with the PROCEED Software should be documented at [the public user docu](https://docs.proceed-labs.org/)

## Naming Convention

- Variables as camelCase with an initial lowercase letter: `const cpuAverage`
- Resources and files containing graphical Content, like .vue files, use PascalCase with an initial uppercase letter: `ProcessEditorView.vue`
- Functionalities and Libraries, usually .js files, in kebap-case: `bpmn-modifications.js`

## Code Conventions

- use Prettier like explained in the [Installation Guide](Installation-and-Configuration-for-Development)
  - before every _commit_ there is a Prettier run automatically done with husky/git hooks, and it is also checked in the CI pipeline
  - we also have ESLint but it is for restricting some JS environment features

## Trunk Based Development

Our monorepo is setup to make use of [Trunk Based Development](https://trunkbaseddevelopment.com/) where all contributors frequently merge directly into main without any long-lasting feature branches. This allows for Continuous Deployment and avoids merge hell. One important concept is to never break the build. So all unstable changes should be commited in a way, that they don't disrupt production (see Feature Flags below).

You should create Branches/Pull Requests very often for every little achievement. Sometimes this is not possible, then use Feature Flags. But also Feature Flags are not always useful (e.g. too many IFs), then there is a little exception which should not often be used:

![image](https://github.com/PROCEED-Labs/proceed/assets/70608052/825f8729-1d42-4a65-ad21-439d41ae8ce9)


## Feature Flags

In order to enable Trunk Based Development, we make use of Feature Flags. They are simple booleans collected in a file, that enable/disable certain features for a variety of reasons. Compared to long-lasting feature branches (where a feature is enabled by merging and disabled by a roll-back), they allow to quickly change which combination of features is enabled without complex changes to the source files themselves.

## Testing

- try to write test code before you start writing the actual functionality (TDD)
  - we are aware that is is not always easy to do (especially if you have a lot of mocking), so it is sometimes okay to not have everything tested
  - you can find example tests in the project folders

- _Unit Tests:_ we usually use _jest_
  - before every _push_ to the repo, the tests of the Engine and the MS are automatically executed
  - start the tests manually: `yarn `
- _E2E Tests:_
  - For the graphical interfaces (mainly the MS), we use Playwright. [See here](E2E-Testing-the-GUI-with-Playwright)

## Libraries

We try to have a low footprint and an understanding of the underlying code, so:

- if possible, don't introduce new libraries
- don't duplicate code, reuse it

![image](https://user-images.githubusercontent.com/70608052/234568759-c87d555c-cc53-45db-b4c9-51db637e11b7.png)


- _Add Dependencies:_ navigate into the project folder, e.g. `cd src/management-system`, and use `yarn add [--dev] eslint` to add a dependency => this automatically add the dependency to the `package.json` of the current project but hoist the installation to `root/node_modules` (instead of the `node_modules` folder of the current project)
   - there is only one `yarn.lock` file in the root of the PROCEED repo

## Debugging

Read how to [Debug the MS and the Engine](Debugging)

## Errors

[see the wiki page about how to handle Errors](Error-Handling)



