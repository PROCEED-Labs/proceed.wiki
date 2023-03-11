
To debug the applications in VS Code:

1. set some Breakpoints with the mouse in the editor
1. open the "Run" view on the left
1. select the correct launch profile from the drop down menu (e.g. "Launch PROCEED") and start the debugging

![image](https://user-images.githubusercontent.com/70608052/224482803-441dc060-2fe9-498f-9dc8-7042ba270fa4.png)

## Debugging the PROCEED Engine

For development, you start the PROCEED Engine with its implementation for the NodeJS  runtime (the Engine has multiple implementations for different Architectures).  In order to debug code, NodeJS offers the ability to specify an [`--inspect` flag](https://nodejs.org/en/docs/guides/debugging-getting-started/).

The Engine consists of two parts: [the Native Part and the Universal Part](Cross-Platform-Framework).  First, the NodeJS implementation starts the Native Part in a separate OS process, and then the Universal Part as a child process. However, giving a port with the inspect flag (like VS Code does) would mean that the NodeJS child process, as it gets forked, would [inherit the same executive arguments](https://nodejs.org/api/child_process.html#child_process_child_process_fork_modulepath_args_options) (including the debug port). This leads to the problem of the child process encountering an `address in use` error while trying to use the same port as the parent process.

For that reason, the code checks prior to forking if an inspect flag is present and changes the port, if so. This means that the child process (the universal part of the proceed engine) is always listening on the same debug port: `59130`

By using the `autoAttachChildProcesses` property of the VS Code launch configuration, you can automatically attach the debugger to the child process. Now you can debug both processes (the native NodeJS part and the universal JS part of the proceed engine) in VS Code. The `launch.json` is included in the proceed-engine git repo.

> Note that it is normal, that you see the `debugger listening` and `debugger attached` messages twice, as they appear for both, the parent process and the child process.

<img width="1152" alt="Bildschirmfoto_2019-03-05_um_18 21 51" src="https://user-images.githubusercontent.com/70608052/224482867-a6deccdf-d5a8-498c-9e26-52bb0a746f3e.png">



## Background Proceed-Management-System

There are three possible ways to debug the different parts of the Proceed-Management-System:
1. using your browsers (/electrons) devtools to set breakpoints and step through the code directly in the browser window (/renderer process)
2. using VS Code to set breakpoints and step through the code
3. using the Vue Devtools Extension for your browsers devtools to inspect and debug vue specific functionality (e.g. how the data in your components behaves)

#### 1. Browser Devtools

To debug using your browsers devtools you have to start either the browser or electron version of the ms in development mode and open the correct tab in your devtools (e.g. sources in Chrome or Chromium). The next step is to locate the source file with the code you want to debug in the file structure that should be somewhere in the tab. The sources for the .vue files should be under `webpack:///src/frontend` the ones for the .js files under `webpack:///./src/frontend`. After selecting the correct file you should be able to debug it like you would do in an IDE.

> Firefox doesn't seem to give you both `webpack:///src/frontend` and `webpack:///./src/frontend`

![Bildschirmfoto_vom_2020-06-12_16-04-48](https://user-images.githubusercontent.com/70608052/224482932-776722ff-e579-4ff3-bd35-d9a26b0c3f32.png)


Above you can see an example from the Chromium browser where we have opened the sources tab in the devtools opened a vue file and set a breakpoint which was then stopped on when this part of the code was executed. You can also see the call stack and the panel for the current variable state.

#### 2. VS Code 

>To be able to debug the frontend parts of the MS from inside VS Code you will have to install the [Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome) extension for VS Code.

###### 2.1 Electron

In case you want to debug the Electron application you can just open the Run view in VS Code mentioned above and select `Electron:All`. This should start the Electron application and allow you to set breakpoints inside VS Code which should be stopped on when they are hit after which you can step through the code.

> Beware: If you try to step into a function in a .js file from a .vue file the debugging view might show you the top of the file instead of the correct function. You can either keep stepping on until the debugger jumps back and then step into the function again which should work correctly or get around this by placing a breakpoint inside the function and then continue execution.

###### 2.2 Web Client

If you want the debug the web client of the server version of the MS you have to start the server and optionally the webpack-dev-server and then start either chrome or chromium [following these instructions](https://github.com/Microsoft/vscode-chrome-debug#attach). Afterwards you can go to the Run view in VS Code and select `Attach to web client`. This should now allow you to set breakpoints and to step through the code when a breakpoint is hit.

###### 2.3 Server

If you want to debug the server then open the Run view in VS Code and select `Launch MS Server`. 
This will start the server and allows you to set breakpoints inside the server code. It will also start a webpack-dev-server hosting the frontend which you could debug simultaneously following the instructions under 2.2.


#### 3. Vue Devtools Extension

> You might need to install the [Vue Devtools Extension](https://github.com/vuejs/vue-devtools) in your browser. Just look in the add-on marketplace of your browser to find it

If you want to observe changes in the state of a vue component or store you can use the aforementioned Vue Devtools Extension in the Chrome Devtools of a running Management System.

It should look similar to the following: 
![Vue_Dev_Utils_Components](https://user-images.githubusercontent.com/70608052/224482984-176776f4-04e1-4dca-ada5-13ac00ee4315.png)



**Components**:
Shows all currently rendered components. You can traverse the component tree like you would in the *normal* Elements tab on the left and see the current state (what is stored in data, its props etc.) of a selected component on the right.

**Vuex**:
Shows mutations on the vuex store. You can see which mutations occurred in the time of recording on the left and inspect their payload and the state of the store at that moment on the right.

**Events**:
Shows information about recorded events. You can see recorded events their type and where they occurred on the left and inspect their payload on the right. 

