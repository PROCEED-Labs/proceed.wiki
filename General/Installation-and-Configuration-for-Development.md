> _Hint Windows:_ in Windows you can use the normal command line, but then the installation of the dependencies need a little bit more time because some dependencies have to be build for Windows with node-gyp. You can also use the [Windows Subsystem for Linux (WSL)](https://docs.microsoft.com/en-us/windows/wsl/install-win10) with Ubuntu (and the build-essentials toolchain), but the WSL can bring other challenges (maybe graphical electron interface) and is not completely tested

> _Hint Mac OS with ARM CPUs:_ Chrome (Puppeteer) and Electron must be adapted for the new ARM CPUs. Install [new Chrome like here](https://linguinecode.com/post/how-to-fix-m1-mac-puppeteer-chromium-arm64-bug) and manually set the Electron version to 11.0.0 or higher



## Configure and Install necessary tools, development environment and extensions

### Git

Install [Git](https://git-scm.com/) on your system.

### Node and npm

Install the current [Node.js version](https://nodejs.org/). At least: **> 12.18.3**

For **Linux and MacOS** there is the [node version manager](https://github.com/nvm-sh/nvm#installing-and-updating), which gives you a really easy way of installing Node and updating it. There is also a similar [project for **Windows**](https://github.com/coreybutler/nvm-windows)

### Yarn

Because we have multiple workspaces in our Git Repo, PROCEED uses `yarn`. Install it for your OS: https://yarnpkg.com/en/docs/install


### Vue

For our Management System (MS) and other software with GUIs we use [Vue.js](https://vuejs.org/v2/guide/). Here are some recommended installations:

#### Vue Libs and Vuetify

Install: automatically installed with the project dependencies

For the project we use many Vue-specific libraries, e.g. vuex, vue router, vuetify. 

#### Vue Cli

The MS is created out of pluggable modules with the [Vue Cli](https://cli.vuejs.org/guide/) 

Install the `vue` cli command globally: `yarn global add @vue/cli`.  
Check afterwards if you have the right version: `vue --version`

#### Vue Devtools

Install the development addons for Vue.js for your Browser: https://github.com/vuejs/vue-devtools



### Electron Build

For building the Electron apps for multiple plattforms, you need to install further dependencies like Wine. See: https://www.electron.build/multi-platform-build#linux


### Prettier

Install: automatically installed with the project dependencies  
Can also be done globally: `npm install --global prettier`

To simplify linting and avoid unnecessary discussions about trivial style guide choices in PRs we use prettier in order to automatically format all code in the codebase to follow a common style guide. While ESLint allows for extensive, custom formatting rules, it usually fails to provide an automatic fix for the majority of errors. This causes a lot of build time errors, if linting is checked beforehand and requires the developer's attention to implement manual fixes, which add no additional value to the software other than code quality. With prettier you can achieve the same effect on increased code quality by enforcing a common style guide while simultaneously avoiding the work overhead for the individual developer.

### Husky 

Install: automatically installed with the project dependencies

Husky provides the ability to utilize git hooks and run commands on them. We use husky to automatically apply prettier on the staged changes before every commit, in case the IDE did not do this on save (see below for VS Code) and run the tests before every push. Husky is installed automatically through the initial `yarn install` and does not require any additional setup.

### IDE

We use [VSCode](https://code.visualstudio.com/) as our default IDE, so most of the following recommendations are for that IDE. But use can also use every other IDE you like.

#### VSCode Extension: Prettier

Install: [VSCode Link](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

We have a `.vscode/settings.json` file in the root of our monorepo that configures VS Code to automatically format on save. VSCode does not use prettier by default for formatting but has to be instructed to do so. In order to get it to use prettier, you have to install the VS Code extension from the link above. Now all JavaScript, VUE, HTML, CSS and markdown files will be automatically formatted by prettier on every save in VS Code.

#### VSCode Vue Extension: Vetur

Install: [VSCode Link](https://marketplace.visualstudio.com/items?itemName=octref.vetur)  
[Doku](https://vuejs.github.io/vetur/)

#### VSCode Vue Extension: EditorConfig

Install: [VSCode Link](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)  


## Git Project cloning

- It is possible to use the git HTTPS method with username/password authentication to clone the repo
- You can also use the ssh `git@...` clone method with your public SSH key with **no** passwort
  - You can find the installation and key creation instructions [here](https://docs.gitlab.com/ee/ssh/)
  - If you are using Windows 10, you can easily generate a SSH Key by opening the Windows Command Prompt, typing `ssh-keygen` and clicking enter on all preferences. You can then find your public key in `C:\Users\<YourUserName>\.ssh\id_rsa.pub` and add it to your SNET GitLab account under `Settings -> SSH Keys`
  - 1. test if it works with: `ssh -T git@gitlab.com`
  - if you have and use other ssh keys for different servers, add a configuration entry to `~/.ssh/config`:

```
Host gitlab.com
  Preferredauthentications publickey
  IdentityFile ~/.ssh/id_ed25519_priv_snet_git_key
```

After Git installation and connection use `git clone ...` to clone the Repo.



## Installation of the PROCEED systems

Install and run all software how it is described in the [README](https://gitlab.com/dBPMS-PROCEED/proceed) file of the project. Usually this involves:
- `yarn` (abbr. for `yarn install`): you need an internet connection for this
- `yarn dev`: start the PROCEED Engine in dev mode
- `yarn dev-ms` start the PROCEED Management System in dev mode
- `yarn test [directory]`: start the tests
- `yarn build` build the production version of the Engine



## Developing for PROCEED

1. make sure you have the development environment properly configured and every extension enabled
   - Add Dependencies: navigate into the project folder, e.g. `cd src/management-system`, and use `yarn add [--dev] eslint` to add a dependency => this automatically add the dependency to the `package.json` of the current project but hoist the installation to `root/node_modules` (instead of the `node_modules` folder of the current project)
   - there is only one `yarn.lock` file in the root of the PROCEED repo
2. Ideally: write tests before writing the actual source code (like TDD development style). You can find example tests in the projects