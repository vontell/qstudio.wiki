The circuit editor has a well-defined data type which is used to convert circuits to and from a graphical representation, `.qasm` file, and a `.qstudio` file. In fact, this `.qstudio` file type is simply a JSON object with the following definition.

```javascript
{
    wires: [              // An in-order list of wires on the circuit
        {
            type: 0 || 1, // 0 if wire, 1 if truncation
            qubit: int,   // Integer 0 - 4 which represents the initial qubit on this wire (see below)
        },
        ...
    ],
    gates: [                             // A list of gates/components and their positions/information
        {
            position: [wire, index],    // A 2-element array indicating the initial position of this gate (top-left)
            type: gateType,             // An integer representing the gate type (which may be a predefined type or Custom)
            endPosition: [wire, index], // An optional position indicating the end position of the gate, for items such as CNOT gates
            properties: {}              // An options dictionary of additional properties which may be used when the type of gate is Custom (i.e. the name of a gate and additional wires that it may act upon)
        },
        ...
    ]
```

The initial qubit on a wire may be one of the five types below:
```
    0: A qubit with state |0>, or the logical 0
    1: A qubit with state |1>, or the logical 1
    2: A qubit with state |+>, or the result of H|0>
    3: A qubit with state |->, or the result of H|1>
    4: The null qubit, or a wire with no initial state
```