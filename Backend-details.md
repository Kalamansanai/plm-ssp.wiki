# Backend details

## Full entity diagram

```mermaid
graph TD
	Site== 1:N ==>OPU
	OPU== 1:N ==>Line
	Line== 1:N ==>Station
	Station== 1:N ==>Location
	Location-. 1:1 .-Detector
	Job== 1:N ==>Task
	Location-. 1:N .-Task
	Task== 1:N ==>TaskInstance
  Task== 1:N ==>Step
	Task== 1:N ==>Object
  TaskInstance== 1:N ==>Event
	Event-. 1:1 .->Step
  Step-. 1:1 .->Object

```

What the arrows mean:

 - Cascade delete: when X is deleted, all Y instances contained by X are deleted

```mermaid
graph LR
	X==>Y
```

 - Set references to null: when W is deleted, all Z instances are kept alive; references in Z to the parent W are set to null

```mermaid
graph LR
	W-.->Z
```

## Company hierarchy

Entities: Site, OPU, Line, Station, Location

These entities represent different levels of the company hierarchy. An entity may contain any number of children entities of the type one level below.  Non top-level entities MUST have a single parent entity. A set of connected entities form a tree structure with a Site entity as the root node. A Location may have a single Detector attached to it.

```mermaid
graph TD
Site1-->OPU1
Site1-->OPU...
Site...
OPU1-->Line1
OPU1-->Line...
Line1-->Station1
Line1-->Station...
Station1-->Location1
Station1-->Location...
Location1-.-Detector1

```

Child nodes of a parent node must all have unique names, but two nodes on the same level with different parents may share the same name. This lets us reuse the same names without having to encode the parent node’s identity into the name.

```mermaid
graph TD
Line1--->Station1
Line1--->Station2
Station1--->1[L1]
Station1--->2[L2]
Station1--->3[L3]
Station2--->4[L1]
Station2--->5[L2]
Station2--->6[L3]

```

Deleting an entity will delete all child entities (cascade delete). An entity can only be deleted if none of the Detectors attached to Locations in the part of the tree below the entity are in the “Monitoring”  state.

### Site

- Id: `int`
- Name: `string`
- OPUs: `List<OPU>`

### OPU (operational unit)

- Id: `int`
- Name: `string`
- Lines: `List<Line>`

### Line

- Id: `int`
- Name: `string`
- Stations: `List<Station>`

### Station

- Id: `int`
- Name: `string`
- Locations: `List<Location>`

### Location

Places on a Station where a Detector can be attached. Optionally contains a snapshot, which is a still camera frame produced by a Detector attached to the Location.

- Id: `int`
- Name: `string`
- Detector: `Detector?`
- Snapshot: `Image?`

## Detection-related entities

### Detector

Represents a single-board computer or microcontroller equipped with a camera. 

- Id: `int`
- Name: `string`
- MacAddress: `MacAddress`
- IpAddress: `IpAddress`
- State: `DetectorState`
- Location: `Location`

### Job

Represents a grouping of related Tasks. 

- Id: `int`
- Name: `string`
- Tasks: `List<Task>`

### Task

Represents a manual assembly process as a set of Steps.

- Id: `int`
- Name: `string`
- Type: `TaskType`
- Location: `Location`
- Instances: `List<TaskInstance>`
- Objects: `List<Object>`
- Steps: `List<Step>`
- State: `TaskState`

### Object

Represents the identity of a physical object, as well as its expected location on the camera output of a Detector. 

- Id: `int`
- Name: `string`
- Coordinates: `ObjectCoordinates`

### Step

Represents an expected change in the state of an Object.

- Id: `int`
- OrderNum: `int`
- ExpectedInitialState: `ObjectState`
- ExpectedSubsequentState: `ObjectState`
- Object: `Object`

### Task Instance

Represents a running or already finished instance of a Task. Used to group related Events together.

- Id: `int`
- Result: `TaskInstanceResult?`
- Events: `List<Event>`

### Event

Represents an event which occurred during the assembly process. Contains a timestamp and a reference to a Step.

- Id: `int`
- Timestamp: `DateTime`
- Result: `EventResult`
- Step: `Step`

## Supporting types

### TaskState

Enum (Active | Paused | Inactive)

### TaskType

Enum (ToolKit | ItemKit | QA)

### DetectorState

BitField (Off | Standby | Monitoring | Streaming | Locating)

### ObjectCoordinates

- X: `int`
- Y: `int`
- Width: `int`
- Height: `int`

### ObjectState

Enum (Present | Missing | Uncertain | UnknownObject)

### TaskInstanceResult

Enum (Completed | Abandoned)

### EventResult

- Failure: `boolean`
- FailureReason: `string?`

## Modeling considerations

### Object vs. Template

Previously, Templates were used to designate a part of an image where a physical object is supposed to be. These Templates were never reused; if you wanted to detect multiple state changes during the lifecycle of an object (e.g. object is taken out of the tray → same object it put back on the tray), you’d have to create the same Template for the object multiple times. The relationship between physical objects and Template is not 1:1, but 1:N.

If you wanted to resize the object, or move it to a different spot, you’d have to separately resize / move all Templates for the object. 

This can be solved by detaching the “coordinates” and the “state change” properties of the Template to separate entities (Object and Step). Objects will only contain a name and a set of coordinates. Steps will each reference a single Object, and will describe the change in the state of the physical object that is expected to happen. Because multiple Steps may reference the same Object, you only need to create one Object for each physical object on the tray.

### Template (step) ordering

Previously, Tasks were either unordered or ordered. 

Unordered Tasks contained a set of Templates that was all monitored in parallel. The Task’s `Ordered` property was set to `false`, and the child Templates’ `OrderNum`s were required to all be `null`.

Ordered Tasks contained a set of Templates that were monitored one-by-one in a specified order. The Tasks’ `Ordered` property was set to `true`, and the child Templates’ `OrderNum`s ranged from 1 to N, where N = the count of Templates. Multiple Templates inside the Task having the same `OrderNum` value was forbidden. The sequence of `OrderNum`s must not skip numbers.

The problem with this approach is that you are unable to model a scenario where the Task is ordered, except for a set of (perhaps identical, e.g. screws) objects which can be removed from the tray in any order. To handle this in the worst case, where these set of objects are in the middle of the process, you’d have to:

- create an unordered Task 1 for the beginning on the process
- create an ordered Task 2 for the middle of the process for the set of objects
- create an unordered Task 3 for the end of the process
- instruct the CAA to run these Tasks in the correct order 1→2→3

Step ordering can be modeled in a more correct way by:

- removing the `Ordered` property from Task
- making the `OrderNum` property on Step required
- allowing child Steps of a Task to share the same `OrderNum`

A Task can be made completely unordered by setting all child Steps` `OrderNum` to the same value. 

A Task can be made completely ordered as done previously *(note that the previous constraint that the sequence of `OrderNum`s can’t skip numbers shouldn’t be necessary; if we have two Steps with the `OrderNum`s 1 and 3, it should be obvious that the order is 1→3, even though it’s not semantically correct, because 2 is missing)*

A Task can be made partially unordered by having two or more Steps with the same `OrderNum`. For example, if X screws have to be removed from the tray as the Nth step of the process, assign N to the `OrderNum` of all X screws.

### Step “expected change” modeling

As of now, there are 4 possible Object states, as defined in the `ObjectState` enum:

- Present: the object is present on the tray
- Missing: the object is missing from the tray
- Uncertain: the object’s state can’t be determined (e.g. covered by the operator’s hand)
- UnknownObject: an object is present on the expected location, but it’s the wrong object

I’ve found 2 ways of modeling this that I think are equivalently correct, and which one you choose is an implementation detail:

1. Single `ExpectedChange` property with the possible values `Remove` and `Replace`
2. A `ExpectedInitialState` and a `ExpectedSubsequentState` property (TODO: explain why I chose this)

### Snapshots on Locations & Task—Location relationship

A new requirement regarding Tasks is that Tasks contained by a single Job should be able to reference different Locations, e.g. Task 1 monitors the state of a tray on Location 1, while Task 2 monitors a set of tools on Location 2, which are necessary to assemble the object from the parts on the tray on Location 1. These Tasks are clearly related and should be grouped into the same Job. This wasn’t possible to model previously because the 1:1 relationship between Job and Location.

The solution is to sever the relationship between Jobs and Locations and instead tie the Tasks to Locations. A Location may have several Tasks related to it, but the Detector attached to the Location may only run one at time. 

This change also necessitates moving the Snapshot property (the image that is shown on the task editor interface) from the Job to the Location entity.

### Task instances

The TaskInstance type was introduced as a way to group related Events together. Previously, Events could only be accessed from a global list that contains all Events ever recorded by the application. If you wanted to only see the Events which occurred during a particular execution of a Task, you could filter the global list by the Task itself, but the result would contain the Events for *all* executions.

### Up to one ongoing instance per task & TaskState

Only one instance of a task may be ongoing (i.e. active or paused) at any time. This is because the Task is tied to a single Location, and at most one Detector can be attached to a Location, which means the implicit relationship between Task and Detector is one-to-one.

If a task instance is paused, it must either be completed or abandoned before a new instance of the same task can be started. This is mostly for simplicity and will remain this way until being able to "postpone" completions of assembly processes becomes a requirement.

This means that keeping track of the current state of TaskInstances becomes unnecessary because only one of them may have a state other than "Inactive". This lets us move the current state to the Task entity itself (TaskState).

### Detector state & detector errors

### Persistent events

## Constraints (incomplete)

### Company hierarchy:

- Can only delete entity if none of the Detectors attached to Locations in the part of the tree below the entity are Monitoring
- Child entities of a parent entity must all have unique names, but two entities on the same level with different parents may share the same name

### Location

- at most 1 Detector can be attached to a Location
- Snapshot can only be created if a Detector is attached

### Detector

- Name must be unique
- MAC addresses must be unique within the system
- Since `State` is a bitfield, multiple states can be active at the same time. The allowed combinations are:
    - Off
    - Standby
    - Streaming
    - Monitoring
    - Locating
    - Streaming & Locating
    - Streaming & Monitoring
- Detectors can only be deleted in `Off` state
- Detectors in `Monitoring` state can’t be detached
- An attached Detector can’t be in `Locating` state
- Commands can’t be sent to Detectors in `Off` state

### Job

- cannot be deleted while a child Task is running

### Task

- can only be created on a Location which has a Snapshot
- can only be started if a Detector is attached to the Location in `Standby` or `Streaming` state
- can only be stopped if the Detector’s `Monitoring` state bit is set
- cannot be updated or deleted while an instance is running

### Step

- Multiple Steps with the same `Order` value referring to the same Object may not exist

### Object

- its coordinates must be within bounds