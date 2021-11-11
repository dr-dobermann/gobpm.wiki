# Welcome to the gobpm wiki!

**gobpm** -- BPMN-compliant process execution engine written on Go. 

## BPMN 2.0 conformance

The main goal of the project is to create effective business-process execution engine with Process Execution Conformance as stated in OMG's BPMN standard. Current version of BPMN standard is 2.0.

**gobpm**, according to claimning Process Execution Conformance, MUST fully support and interpret the operational semantics and
Activity life-cycle. **gobpm** MUST fully support and interpret the underlying metamodel.

**gobpm** MUST support import of BPMN Process diagram types including its definitional Collaboration

## Module structure

**gobpm** is initially splitted on two main modules:

- model -- module to load/save or create process model with all checks needed.

- thresher -- run-time engine to execute processes loaded/created in model module

