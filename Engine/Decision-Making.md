In the PROCEED Engine there is one _Decider_ component containing a _Router_ that determines to which Engine sent the next upcoming task. The decision is based on different constraints.

The routing process involves multiple stages in which machines are filtered, until the router is left with a set of nodes which are all considered optimal.

![Router_Process_New_Decentralized](uploads/e7e7334a850c702d41121ec0526bd0a1/Router_Process_New_Decentralized.png)

There are  _hard_ and _soft_ constraints (also called _requirements_). A machine is considered optimal if it satisfies all hard constraints, and achieves the highest (weighted) score based on soft constraints.

The evaluated _attribute_ of a constraint, e.g. the available memory, can be both -- a hard and soft constraints.
For example, saying that the available memory needs to be over a specific value is a hard constraint, but saying that the engine with the most available free memory should be taken is a soft constraint.

In the following sections we first give an overview about example use cases and then we define the structure of hard and soft constraints.

## Categories of Constraints

There are four places a constraints can be valid for:

- **Next Flow Node**: usually the requirements for the next activity
- **Process**: requirements concerning the complete process
- **Process Participant**: constraints concerning and coming from the process worker/user of a process
- **Environment**: constraints set by the machine owner


## Next Flow Node and Process Constraints (examples)

see here: https://docs.proceed-labs.org/concepts/bpmn/bpmn-constraints/#currently-supported-constraints



### Use Cases

Use-Cases for Hard Constraints include, but are not limited to:

- Restricting the execution of an activity to a specific user, network, device
- Defining minima or maxima of machine attributes, like:
  - CPU Cores
  - Avg. CPU Load
  - RAM
  - Disk Space
- Calculate the distance and time to travel from one machine to other geographic locations, using an API like Google Maps



## Hard Constraints

Hard constraint are Boolean expressions which can be used to define requirements that must be satisfied by a machine in order to be potentially optimal. 

### Constraint Structure

`attribute-operand constraint-operator constraint-operand`

- `attribute` (aka "Name") defines to which attribute the constraint is applied on, e.g. CPU
- `constraint-operator` (aka "Condition") defines _how_ the `attribute-operand` is constraint e.g. `<`, `>`, `==`.
- `constraint-operand` (aka "Value") is the requirement the attribute operand needs to adhere, e.g. 4 

> Complete example: CPU > 4

In the PROCEED Engine, the underlying value of the `attribute` can be resolved by the data about machines returned from the `machine` module. See [machine information](Engine/Universal/Machine/Machine-Information).

Constraints are represented inside the BPMN XML within an extension element either as part of the complete process or as part of one flow element. See [BPMN constraints](https://docs.proceed-labs.org/concepts/bpmn/bpmn-constraints/).

All single constraint definitions are AND connections, i.e. every given constraint must be fulfilled.
If the constraint value contains an Array, it is an OR connection, i.e. only one value must be fulfilled. 



### Type-Sensitive Evaluation of Attribute Operands

`attribute-operand` is type-checked upon evaluation. If the underlying value is a function, it will be executed. The result will be substituted with the existing `attribute-operand` before the whole Boolean expression is evaluated. This is useful if the value must be dynamically calculated upon evaluation e.g. measuring the time it would take to travel from the machine to a geographic location defined in the activity.

### Available Constraint Operators

Hard constraints support all comparison operators available in JavaScript. See [comparison operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Comparison_Operators) and [logical operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_Operators). However some of these operators might not be useful in the context of hard constraints.



### Usage Examples for Engine Developers

See [router.test.js]() for more test cases. 

#### Instantiate and Evaluate a Hard Constraint

```js
it('should return true if constraint is satisfied', () => {
    // Instantiate Hard Constraint.
    const c = new HardConstraint('available_memory >= 1024');

    // Machine data fetched with discovery/network module.
    const machine = { available_memory: 1025 };

    // Evaluate the constraint against a machine.
    expect(c.satisfiedByMachine(machine)).toBe(true);
});
```

#### Hard Constraints with Functions

```js
it('should support functions as attribute operands', () => {
    const c = new HardConstraint('funcThatReturnsFourtyTwo === 42');

    // Functions that are defined on the activity will be mapped to
    // the machine object and executed in its context.
    const machine = {
        funcThatReturnsFourtyTwo: () => 42,
    };

    expect(c.satisfiedByMachine(machine)).toBe(true);
});
```

#### Custom and Unary Constraint Operators

In this example a custom constraint operator was defined. The unary operator, meaning it only accepts one operand, verifies that the machine supports a capability.

```js
it('should support unary operators', () => {
    const c = new HardConstraint('capability_exists take-photo');
    expect(c.operator).toBe('capability_exists');
});
```



## Soft Constraints

Soft constraints can be used to define the direction in which to optimize an attribute. Therefore the only two options are maximization and minimization (`max` and `min`).

Due to the fact that the PROCEED engine is including, but not limited to IOT devices, which are often Microcontrollers, running on very limited resources, only very resource-efficient optimization algorithms can be considered. The current implementation of the router optimizes a problem using a score-based approach.

### (Weighted) Score Optimization

In a score-based optimization the machines attributes are united in a single score function which is then maximized. To make the different units of the attributes comparable, the score function uses the relative values of the attributes. Preferences towards specific attributes can be expressed by prepending weights to the relative values. 

```math
Score(m) = w_1 * \frac{Cores(m)}{max(Cores(M))} + w_2 * \frac{Memory(m)}{max(Memory(M))}
```

### Pareto Optimality

It is possible for multiple machines to achieve the same score, even if the attributes are different. This is logically correct and means that both machines balance out their disadvantages with plenty of other resources. To decrease the likelihood of these cases it is recommend to define both maxima and minima as hard constraints against each attribute.

****









## Architecture of Decider

![PROCEED-Engine_Process_Router](uploads/e2b7c5a777f1520e54331ef29f03a60b/PROCEED-Engine_Process_Router.png)

For the understanding of the implementation it important to know that there is a small difference between the User view (as the constraint developer) and the Decider view on the Constraint Data. 

The Network Component collects every information of the other Engines. But some data is stored multiple times on the Engine, e.g. it is possible that there are multiple User Profiles on an Engine. This data is represented as multiple objects inside an array in the Network Component Representation of an Engine. This can be true for the following objects: `user`, `user.role`, `machine.network`, `machine.display`

The user (as the constraint developer) on the other hand does not need to know the technical details of the internal data structure. The only thing he wants to say is: _The next task should be operated by the user max_, so he only uses `user.name == 'max'` to specify the rule. 

It is the task of the decider to abstract this technical mismatch away.





<details>
<summary>Reasons for evaluating the constraints remotely</summary>

Pro:
- more current result, the continuous data requesting is not needed anymore
- probably less network requests: 1. the evaluation of the local constraints first, can avoid sending requests to external engines, 2. no continuous requests to have a current data set
- privacy: does not tell any private infos, e.g. which user is currently logged in


</details>