The PROCEED [JSDoc documentation](https://docs.proceed-labs.org/api/) is mainly for getting nice overview/understanding of the implemented functionalities **for the developer**.
Especially in the case of the [_Dispatcher_](https://docs.proceed-labs.org/api/module-@proceed_system.html) it can also be thought of as a reference.

If you want to see the JSDoc output before uploading it to the Git Repo, execute this command locally:
```
yarn jsdoc
```

Afterwards the generated HTML files are in `./jsdoc/output_html`. You can open the `index.html` to see the JSDoc documentation.

For common configurations of JSDoc in the repo, [see the README inside the jsdoc folder](https://gitlab.com/dBPMS-PROCEED/proceed/-/tree/master/jsdoc).

This page shows how to add the correct JSDoc keywords to get a good documentation

## Describing classes and functions

Use the usual JSDoc tags to describe functions and classes

- **Overview over all tags: https://jsdoc.app/#block-tags**
- Short Intro: https://jsdoc.app/about-getting-started.html
- Block and Inline Tags: https://jsdoc.app/about-block-inline-tags.html
- Example: https://jsdoc.app/howto-es2015-classes.html


A function/class should usually at least have a JSDoc description (what+why), parameter list with types, and return values.  

```
/**
 * Return the engines running a process with the given id
 * 
 * @param {string} processID - the id of the process the engine is executing
 * @returns {String[]} all engines running instances of the process with the given id
 */
 getEnginesWithProcessID(processID) { ...}
```

**Don't document test classes/files with JSDoc, only use** `/* ... */`

## Vue Component Files

SFC (`*.vue` files) can also be documented. Inside `methods:` you can normally use JSDoc comments before every function.
```
  ...
  methods: {
    /**
     * Deploys the given process
     *
     * @param {string} processToDeploy - process to be deployed as xml
     */
    deployProcess(processToDeploy) {
      ...
```

For `data, props, computed, events` there are special tags that should be used **before** `export default { ...`: [`@vue-prop, @vue-data, @vue-computed, @vue-event`](https://github.com/Kocal/jsdoc-vuejs)

```
...
<script>
  /**
   * @vue-prop {Number} initialCounter - Initial counter's value
   * @vue-prop {Number} [step=1] - Step
   * @vue-data {Number} counter - Current counter's value
   * @vue-computed {String} message
   * @vue-event {Number} increment - Emit counter's value after increment
   * @vue-event {Number} decrement - Emit counter's value after decrement
   */
  export default {
    props: { ...
```

For data, instead of using `@vue-data` on the top, you can alternatively describe it directly in `data()`. The  HTML output is not so nice, but it is actually preferred, because it documents the _Members_ directly where they are declared in the code:
```
 * don't do this:
 * @vue-data {number} currentTab
 *
 */
export default {
  data() {
    return {
      // Preferred:
      /**
       * Indicates the current tab
       * @type {number}
       */
      currentTab: 0,
      ...
```  

## Empty JSDoc blocks

In the code you will often find empty JSDoc blocks like this: `/** */`

So is the absolute minimum so that sth is shown in the HTML output. But if possible, document a little bit more.


## Creating a module or a class

A _module_ or a _class_ creates a new documentation page visible in the JSDoc navigation on the right side.
E.g. in the following picture `@proceed/machine, rotation, writer, ...` are modules (lowercased) and `ConfigHandler, Logging, MachineManager, ...` are classes (capitalized)

![image](uploads/cc714cd000e450aaf892a6781d4e21ac/image.png)

A module is used if the JS file only consists of functions (no class):
```js
/**
 * Description of the modules functions
 *
 * @module @proceed/machine
 */
```

And a class is used, if the JS file contains a class or object, which will be exported and contains further methods:
```js
/**
 * Class for initializing and getting a logger
 *
 * @class
 */
function Logging(){
  ...
```

If you use the ES6 _class_ keyword, the JSDoc `@class` tag is actually not necessary, but recommended. If its an object, this tag is needed.

```js

/**
 * Object that manages the execution of **all** BPMN processes.
 * It is a Singleton.
 *
 * @class 
 * @hideconstructor
 */
const management = {
```

`@hideconstructor` is often needed because it indicates a Singleton and that it's not possible to create a new object out of the class.
Therefore it's also preferred to use the object notation in your code, because it better indicates a Singleton.
If you use ES6 _class_, then make sure to use `@hideconstructor` directly over the constructor.

JSDoc requires a textual description before any JSDoc `@`-tag is used. Alternatively you can use [`@description`](https://jsdoc.app/tags-description.html) at every point.

**Please don't mix functions (@module) and classes (@class) in one JS file.**  
It's possible, but it's not beautiful. 



## Visually Nesting

The modules and classes can be nested to get a good looking tree structure in the JSDoc navigation, as seen in the above picture.

Therefore use `@memberof`. If its under a module, prepend the module name with "module:"
```js
/**
 * Class for initializing and getting a logger
 *
 * @memberof module:@proceed/machine
 * @class
 * @hideconstructor
 */
class Logging {
```

Under a class:
```js
/**
 * @memberof Logging
 * @class
 */
class Logger {
```

#### Multi-Nesting

You can have multiple layers of nesting. 
Separate them by a "."

If the JS class should be under a class, which is already under a module:
```js
/**
 * @memberof module:@proceed/machine.Logging
 * @class
 */
class Logger {
```

If the JS file (@module) should be under a module, which is already under a module:
```js
/**
* @module logLevelUtils
* @memberof module:@proceed/machine.Logging.module:rotation
*/
```

#### Vue Files

Write the module definition and nesting infos before `export default {`

```
import CapabilityInfo from '@/components/capabilities/CapabilityInfo.vue';

/**
 * @module views
 */
/**
 * @memberof module:views
 * @module Vue:Capabilities
 * 
 * @vue-computed machinelessCapabilities
 * @vue-computed capabilitiesWithMachine
 */
export default { ...
```

---

#### Not Recommended

If in a JS file there are functions and classes (the file contains both: @module and @class), the module contains the classes.
So if you want to link to the class (e.g. for nesting it), you have to use a "~":
```js
/**
* @memberof module:@proceed/machine.module:logging~Logging
*/
```
Here a module _logging_ contains a class _Logging_ and is itself under a module _@proceed/machine_