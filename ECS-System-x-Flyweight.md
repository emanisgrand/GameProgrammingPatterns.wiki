## Entity
### The actor. 
This file will contain the rules for constructing the entity, such as rendering instructions and initialization of any **systems**. 

## Component
### The data. 
Usually broken out into several separate files each one containing variables that store specific **data** points used in the **systems** and initialization functions. 

## System
### The action.
System files will contain the actual instructions to carry out run-time actions; Best exemplified in terms of **entity** actions, such as moving, jumping, crying, whatever. The system part of ECS carries this out by calling references to **component** data and setting instructions that use that data. 