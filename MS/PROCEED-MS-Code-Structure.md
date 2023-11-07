The Management System is a software for creating and managing the execution of processes in our BPMS. It is a server application with multiple modules and separated containers.

Frontend Framework:
- [React](https://react.dev/reference/react) with [Next.js](https://nextjs.org/docs)

Component Lib:
- https://ant.design/components/overview/

Icon Libs:
- https://react-icons.github.io/react-icons
- https://ant.design/components/icon


--- 
---

> [!WARNING]
> The following text is old and must be replaced for the new MS.


## MS Source Code Main Libraries

The desktop software is created with the [Electron Framework](https://electronjs.org/docs). 
Because it uses web technologies for creating its applications, the main web framework is [Vue.js](https://vuejs.org/v2/guide/).
Vue brings module development with the so called [Single File Components (SFC)](https://vuejs.org/v2/guide/single-file-components.html), which makes collaborative web development way easier.
As a pre-created component list we use [Vuetify](https://vuetifyjs.com/en/getting-started/quick-start)

Therefore the whole application is built with the [vue cli](https://cli.vuejs.org/guide/) (`vue create|add`). The following plugins were added/selected with `vue create management-system`:

- [`@vue/babel`](https://github.com/vuejs/vue-cli/tree/v3/packages/%40vue/cli-plugin-babel)
  - can _Babel_ be deleted? => not really - it seems Jest needs it for at least transpiling es6 `module` into module.exports
- [`vuex`](https://vuex.vuejs.org/guide/)
- [`router`](https://router.vuejs.org/) -> history mode on
- [_CSS Pre-processor_](https://cli.vuejs.org/guide/css.html) -> [Sass/SCSS (with dart-sass)](https://sass-lang.com/)
- _Linter_ -> [`@vue/eslint`](https://github.com/vuejs/vue-cli/tree/v3/packages/%40vue/cli-plugin-eslint) -> [ESLint](https://eslint.org/docs/user-guide/getting-started) + [Airbnb](https://github.com/airbnb/javascript) config & "Lint on save"
- _Unit Testing_ -> [`@vue/jest`](https://github.com/vuejs/vue-cli/tree/v3/packages/%40vue/cli-plugin-unit-jest) -> [Jest](https://jestjs.io/docs/en/getting-started)
- no "E2E Testing (comes later)
- All configurations are in dedicated files.

Then:
- [`vue add vuetify`](https://vuetifyjs.com/en/getting-started/quick-start) (no custom theme, no custom properties (CSS variables), [Material Design Icons (not Font Awesome)](https://materialdesignicons.com/) => `roboto-fontface` and `@mdi/font`, offline fonts, [a-la-carte components](https://vuetifyjs.com/en/customization/a-la-carte), English)
- [vue add electron-builder](https://nklayman.github.io/vue-cli-plugin-electron-builder/guide/) (Electron version ^6.0.0, Spectron tests) -> this includes [Electron-Builder](https://www.electron.build/) -> for using [Electron](https://electronjs.org/docs)
   - _E2E Testing_ -> [electron-builder tests](https://nklayman.github.io/vue-cli-plugin-electron-builder/guide/testingAndDebugging.html#testing) -> [Spectron](https://github.com/electron-userland/spectron)

Use `vue ui` inside the project folder to have a graphical overview about the project, webpack and its dependencies.

#### Developing the MS

For development you need to install multiple additional software. [See here](General/Installation-and-Configuration-for-Development)

For running the software with the vue plugins, you maybe need to invoke the plugins again inside the ms project folder, e.g. `vue invoke electron-builder`

#### Configurations and Adaptations for running in the PROCEED repo

All configurations are in dedicated files. 
Mainly `vue.config.js` can contain most configurations for plugins, webpack loader and mono-repo adaptions.

- `nodeModulesPath: ['../../node_modules', './node_modules']` added in vue.config.js for [electron-builder](https://nklayman.github.io/vue-cli-plugin-electron-builder/guide/guide.html#native-modules)
- deleted `postinstall` execution script inside the project `package.json` file: not working with mono-repo and only needed [if native modules are used](https://nklayman.github.io/vue-cli-plugin-electron-builder/guide/guide.html#native-modules)
- if there are dependencies that do not work inside a mono-repo, you can use the `nohoist` option inside the root `package.json` (use only if really necessary, google before). Done for: `monaco editor` 
- `postcss.config.js` deleted and [config added in `vue.config.js`](https://github.com/vuejs/vue-cli/issues/1462#issuecomment-526557485) => did not work with mono-repo
- [OPEN BUG for Electron BUILDER](https://github.com/electron-userland/electron-builder/issues/4157) electron version detection problem, => wait for version updates of `vue-cli-plugin-electron-builder` and `electron-builder`, **current temp solution**: version hard coded in vue.config.js (can be deleted if bug is closed)
- Electron-Builder: build options in `vue.config.js`

**Possible extensions (added if needed)**:

- [Adding shared global variables to every CSS](https://cli.vuejs.org/guide/css.html#passing-options-to-pre-processor-loaders) 
- configure debug, icons, blank screen (electron-builder docu): https://nklayman.github.io/vue-cli-plugin-electron-builder/guide/commonIssues.html#blank-screen-on-builds-but-works-fine-on-serve


## MS Source Code Structure

From [electron-builder folder structure](https://nklayman.github.io/vue-cli-plugin-electron-builder/guide/guide.html#folder-structure)

```
├── dist_electron/
│ ├── bundled/..  # where webpack outputs compiled files
│ ├── [target platform]-unpacked/..  # unpacked Electron app (main app and supporting files)
│ ├── [application name] setup [version].[target binary (exe|dmg|rpm...)]  # installer for Electron app
│ ├── index.js  # compiled background file used for electron:serve
│ └── ...
├── public/  # Files placed here will be available through __static or process.env.BASE_URL
├── src/
│ ├── background.[js|ts]  # electron entry file (for Electron's main process)
│ ├── [main|index].[js|ts]  # your app's entry file (for Electron's render process)
│ └── ...
├── package.json  # your app's package.json file
├── ...
```


## Build versions

- TODO: explain here how to build the deployable production versions for the varies OS

## List of third-party _production_ libraries and their use

| Library or Framework | Components | Reason |
| --- | --- | ---|
| [Electron](https://electronjs.org/docs) | Mgmt System | OS-independent (Linux, Mac, Win) development of the Management System, generation of installation files, easy sw updates and distribution|
| [Vue.js](https://vuejs.org/v2/guide/) | Mgmt System, <br> Tasklist | Easy, Front-end JS development |

- TODOs: bpmn-moddle, ...

## MS Overview 

![MS-Component_Overview](uploads/b731a809ae60ac503042499746d229b9/MS-Component_Overview.png)