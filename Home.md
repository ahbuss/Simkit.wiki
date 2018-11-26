# Simkit: An Open Source, Java Implementation of Event Graph Methodology

## Event Graph Methodology

Event Graphs were first developed by Schruben (1983) as a simple, graph-based way of representing discrete event simulation (DES) models. Event Graph methodology uses events as the basic language and building block for designing DES models.

Each DES model consists of a certain number of states which in general will change value over the course of a given simulation replication. States change value "instantaneously" (i.e. in zero simulated time) according to state transition functions.  DES states are thus constrained to have state trajectories that are piecewise constant, with state transitions being the "jumps" from one value to another. Each such state transition is therefore an "event". Thus, defining all events (i.e. all possible state transitions) together with all initial state values completely defines the possible values each state variable can take over the course of a replication. The value of a state variable at any given time epoch in the simulation is a function only of its initial value together with the sequence of state transitions it has had.

Defining the dynamics of a DES model involves specifying the temporal relationship between events. That is, which events might cause other events to be scheduled at some future time. This relationship between events can be represented as a directed graph, with each event being a node and the scheduling relationship between one event and one it schedules as a directed arc.

## Cannonical Event Graph Snippets
![canonical](https://user-images.githubusercontent.com/11321805/49035988-4d91de00-f16b-11e8-9437-e0ccb987bb06.png)

## Example: Multiple Server Queue Model
### Parameters
* {t<sub>A</sub>} = interarival times
* k = number of servers
* {t<sub>S</sub>} = service times

### State Variables
* Q = number of customers in queue (0)
* S = number of available servers (k)
* N = total number of service completions (0)

### Event Graph
![servercomponent](https://user-images.githubusercontent.com/11321805/49036623-0dcbf600-f16d-11e8-9bbd-284c76f0a978.png)
