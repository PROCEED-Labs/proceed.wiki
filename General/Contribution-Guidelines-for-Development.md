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

In order to enable Trunk Based Development, we make use of Feature Flags. They are simple booleans collected in a file, that enable/disable certain features for a variety of reasons. Compared to long-lasting feature branches (where a feature is enabled by merging and disabled by a roll-back), they allow to quickly change which combination of features is enabled without complex changes to the source files themselves, a key aspect to enable merging of WIP branches in Trunk Based Development.

The pipeline of a new feature should generally look like this:
1. A new feature flag is added to the `/FeatureFlags.js` file in the root directory. This feature flag is always `false` in git and only gets switched on in the local dev environment of any dev wanting to work on this new feature but never pushed. Any new, unstable or unfinished code should be excluded with this flag from executing when the flag is `false`. Any existing features should be untouched and continue working as if the changes weren't present ([see this for strategies](https://trunkbaseddevelopment.com/branch-by-abstraction/)). The work can and should be merged at any time without affecting production.
2. If the feature reaches enough maturity to be tested in controlled environments (like staging), the feature flag is converted to a run-time process environment variable. For this, move the feature flag from the previous file into the desired `.env` file (e.g. `.env.research` or the cloud config (GCP environment variables)). Now, the flag is checked with `process.env.FEATURE_FLAG`.
3. Now, after sufficient testing of the new feature, the flag can be removed.
> If the feature is of general purpose, like a refactor or switching to a different logging system, the feature flag can be completely removed from all `.env` files and configs. Every conditional can be removed and the new code becomes a regular, permanent part of the codebase.

> If the feature should be selectively enabled, like a paid feature or something that is only available in certain environments, the feature flag is converted to a resource in our IAM CASL abilities management. Now the check is a normal permission check like all other features with our `<AuthCan>` component etc., than can incorporate different layers like user/space/environment permissions. This gives us more fine-grained control (only enable for certain users/orgs) and is shorter through composition, compared to checking `process.env` _AND_ the user/space abilities. But it moves the feature to the DB (for abilities) and involves more initial setup for CASL types, so it shouldn't be done too early, only when the feature was tested enough in step 2.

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



