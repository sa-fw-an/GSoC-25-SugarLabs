# Architecture and Design
<!--markdownlint-disable-->
## High-Level Architecture Overview

The Music Blocks v4 execution engine follows a sophisticated three-layer architecture designed for modularity, extensibility, and educational effectiveness. Each layer serves distinct responsibilities while maintaining clean interfaces for seamless integration.

### Architecture Layers

1. **Program Layer** (`modules/program`): Handles AST representation and compilation to intermediate representation
2. **Runtime Layer** (`modules/runtime`): Manages execution with scheduler, interpreter, and memory systems
3. **Testing Layer** (`modules/testing`): Provides end-to-end validation with comprehensive plugin integration

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Testing Layer                                │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐    │
│  │ End-to-End Tests│ │  Plugin System  │ │Performance Tests│    │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘    │
└─────────────────┬───────────────────────────────────┬───────────┘
                  │                                   │
┌─────────────────▼───────────────────────────────────▼───────────┐
│                     Runtime Layer                              │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌──────────┐  │
│  │  Scheduler  │ │ Interpreter │ │Symbol Table │ │  Memory  │  │
│  │(4 Queues)   │ │(6 Instruct.)│ │& Resolver   │ │Management│  │
│  └─────────────┘ └─────────────┘ └─────────────┘ └──────────┘  │
└─────────────────┬───────────────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────────────────┐
│                     Program Layer                              │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌──────────┐  │
│  │ AST Nodes   │ │  Compiler   │ │Basic Blocks │ │ IR Gen.  │  │
│  │ (30+ types) │ │& Parser     │ │ Manager     │ │& Validation │
│  └─────────────┘ └─────────────┘ └─────────────┘ └──────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## Fundamental Design Principles

### 1. Separation of Concerns

Each module has clearly defined responsibilities:

- **Program Module**: Static analysis, AST representation, compilation logic
- **Runtime Module**: Dynamic execution, memory management, concurrency control  
- **Testing Module**: Validation, plugin integration, performance measurement

### 2. Type Safety and Validation

The system employs multiple layers of type safety:

- **Compile-time**: TypeScript type checking across all modules
- **AST-level**: Strong typing for all AST node types and operations
- **Runtime-level**: Dynamic type validation during execution
- **Symbol-level**: Type enforcement in symbol table and memory operations

### 3. Extensibility and Plugin Architecture

The design supports future enhancements through:

- **Generic Plugin Interface**: Domain-agnostic external function registry
- **Modular AST Design**: Easy addition of new language constructs
- **Configurable Scheduler**: Support for different concurrency models
- **Pluggable Memory Systems**: Flexible symbol table and memory management

## Key Architectural Decisions

### AST Design: Comprehensive Inheritance Hierarchy

The AST follows a carefully designed inheritance hierarchy ensuring consistency and extensibility:

```text
ASTNodeBase (abstract)
├── Program
│   └── Contains: ASTNode[]
├── Expression (abstract)
│   ├── LiteralExpression (abstract)
│   │   ├── NumericLiteralExpression
│   │   ├── StringLiteralExpression  
│   │   └── BooleanLiteralExpression
│   ├── OperatorExpression (abstract)
│   │   ├── BinaryOperatorExpression (abstract)
│   │   │   ├── ArithmeticExpression (abstract)
│   │   │   │   ├── AddExpression
│   │   │   │   ├── SubtractExpression
│   │   │   │   ├── MultiplyExpression
│   │   │   │   └── DivideExpression
│   │   │   └── ComparisonExpression (abstract)
│   │   │       ├── EqualExpression
│   │   │       ├── NotEqualExpression
│   │   │       ├── LessThanExpression
│   │   │       └── GreaterThanExpression
│   │   └── UnaryOperatorExpression (abstract)
│   │       ├── NegateExpression
│   │       └── NotExpression
│   ├── IdentifierExpression
│   ├── FunctionCallExpression
│   ├── MemberExpression
│   ├── ArrayExpression
│   └── DictExpression
├── Statement (abstract)
│   ├── DeclarationStatement (abstract)
│   │   └── VariableDeclarationStatement
│   ├── AssignmentStatement (abstract)
│   │   └── VariableAssignmentStatement
│   ├── FunctionCallStatement
│   ├── ControlFlowStatement (abstract)
│   │   ├── BranchStatement
│   │   ├── LoopStatement (abstract)
│   │   │   ├── ConditionLoopStatement
│   │   │   └── IterationLoopStatement
│   │   ├── JumpStatement
│   │   └── MatchStatement
│   ├── ContextStatement (abstract)
│   │   ├── ModifyingContextStatement
│   │   └── DeclarativeContextStatement
│   └── SequenceAlterStatement
└── FunctionDeclaration (abstract)
    ├── ThreadFunctionDeclaration
    └── CustomFunctionDeclaration
```


### Memory Model: Three-Tier Scoping with Thread Isolation

The memory system implements a sophisticated scoping model optimized for concurrent execution:

#### Scope Hierarchy

1. **Global Scope**: Variables shared across all threads and functions
2. **Thread Scope**: Variables specific to each execution thread
3. **Local Scope**: Variables within specific function calls

#### LayeredMap Implementation

The `LayeredMap` provides efficient scope shadowing:

```typescript
class LayeredMap<K, V> {
    private layers: Map<K, V>[] = [];
    
    // Lookup searches from top layer down to bottom
    get(key: K): V | undefined {
        for (let i = this.layers.length - 1; i >= 0; i--) {
            if (this.layers[i].has(key)) {
                return this.layers[i].get(key);
            }
        }
        return undefined;
    }
    
    // Set always operates on top layer
    set(key: K, value: V): void {
        this.topLayer().set(key, value);
    }
}
```

This design enables:

- **Variable Shadowing**: Local variables can shadow global ones
- **Automatic Cleanup**: Scopes are automatically popped when functions return
- **Thread Safety**: Each thread maintains its own scope stack
- **Performance**: O(1) access for most common operations

### Symbol Table: Type System with Access Control


#### Symbol Types and Metadata

```typescript
interface SymbolMetadata {
    type: DataType;           // number, string, boolean, array, dict, enum
    symbolType: SymbolType;   // user, system, function, parameter
    accessControl: {
        read: ExecutionContext[];
        write: ExecutionContext[];
    };
    constraints?: {
        enum?: string[];      // Valid values for enum types
        arrayType?: DataType; // Element type for arrays
        dictTypes?: Record<string, DataType>; // Property types for dicts
    };
}
```

#### Access Control System

The system implements context-aware access control:

- **User Programs**: Limited to user-defined variables and functions
- **Main Program**: Access to user variables and some system variables
- **System Context**: Complete access to all symbol types including protected system variables

This prevents students from accidentally modifying critical system state while allowing educational exploration.

### Intermediate Representation: LLVM-Inspired Structure

The IR design borrows concepts from LLVM while remaining tailored for educational programming:

#### Structure Hierarchy

```text
IRProgram
├── IRFunction (start1, start2, custom functions)
│   ├── IRBasicBlock (labeled blocks for control flow)
│   │   └── IRInstruction[] (sequence of operations)
│   └── BasicBlockGraph (control flow relationships)
└── FunctionRegistry (external function mapping)
```

#### Complete Instruction Set

The interpreter supports six core instruction types covering all execution scenarios:

1. **SymDeclareInstruction**
   - **Purpose**: Declare new symbols in current scope
   - **Parameters**: `variableName: string`
   - **Example**: `SymDeclare myVariable`

2. **SymAssignInstruction**  
   - **Purpose**: Assign values to symbols with complex expression support
   - **Parameters**: `variableName: string, value: any`
   - **Examples**: 
     - `SymAssign x, 42`
     - `SymAssign result, (x + y * 2)`
     - `SymAssign obj.property, "value"`

3. **SymQueryInstruction**
   - **Purpose**: Retrieve symbol values for use in expressions
   - **Parameters**: `sourceVariable: string, targetVariable: string`
   - **Example**: `SymQuery x, temp1` (stores value of x in temp1)

4. **CallInstruction**
   - **Purpose**: Execute external functions or user-defined functions
   - **Parameters**: `functionName: string, parameters: any[]`
   - **Features**: Automatic blocking detection, return value handling
   - **Examples**:
     - `Call playNote, ["C4", 1, 100]`
     - `Call forward, [10]`

5. **JumpInstruction**
   - **Purpose**: Unconditional control flow transfer
   - **Parameters**: `targetLabel: string`
   - **Example**: `Jump loop_start`

6. **CompareJumpInstruction**
   - **Purpose**: Conditional branching based on comparison
   - **Parameters**: `operator: string, left: any, right: any, trueTarget: string, falseTarget: string`
   - **Operators**: equal, notEqual, lessThan, greaterThan, lessThanOrEqual, greaterThanOrEqual
   - **Example**: `CompareJump equal, x, 10, end_loop, continue_loop`

### Concurrent Execution: Four-Queue Scheduler

The scheduler implements a sophisticated concurrency model designed specifically for educational programming with musical timing requirements:

#### Queue Specialization

1. **Run Queue**: Threads ready for immediate execution
   - **Purpose**: Active threads that can execute instructions
   - **Management**: Round-robin scheduling with time slicing
   - **Time Slice**: Configurable instruction count per execution slice

2. **Wait Queue**: Time-based blocking operations
   - **Purpose**: Threads waiting for time delays (e.g., note durations)
   - **Management**: Priority queue ordered by wake-up time
   - **Precision**: Millisecond-accurate timing for musical applications

3. **I/O Queue**: Non-blocking I/O operations
   - **Purpose**: Threads waiting for I/O completion
   - **Management**: Retry mechanism with configurable intervals

4. **Event Queue**: Event-driven execution
   - **Purpose**: Threads waiting for specific events
   - **Management**: Event name mapping with timeout handling


### Plugin Architecture: Domain-Agnostic with Music Blocks Specialization

The plugin system provides a generic interface while supporting Music Blocks-specific requirements:

#### Core Plugin Interface

```typescript
interface IPlugin {
    name: string;
    execute(args: PluginArgs[], context?: ExecutionContext): PluginResult;
}

type PluginResult = 
    | { type: 'immediate'; value?: unknown }
    | { type: 'blocking'; duration: number; value?: unknown }
    | { type: 'io_wait'; resource: string; value?: unknown }
    | { type: 'event_wait'; eventName: string; value?: unknown };
```

#### Scheduler Integration

Plugin results automatically integrate with the scheduler:

- **Immediate**: Thread continues in run queue
- **Blocking**: Thread moves to wait queue for specified duration
- **I/O Wait**: Thread moves to I/O queue until resource becomes available  
- **Event Wait**: Thread moves to event queue until event occurs

This design enables seamless integration of time-based musical operations with the concurrent execution model.

## Data Flow and Integration Patterns

### Compilation Flow

```text
Visual Blocks/AST Creation
         ▼
AST Validation (type checking, symbol resolution)
         ▼
Compiler.compile() - Function registration
         ▼
Parser.parse() - AST traversal and IR generation
         ▼
BasicBlockManager - Control flow organization
         ▼
IRProgram - Executable intermediate representation
```

### Execution Flow

```text
IRProgram Loading
         ▼
Thread Creation (one per start function)
         ▼
Scheduler.start() - Begin execution
         ▼
IRInterpreter.executeSlice() - Instruction execution
         ▼
Plugin/External Function Calls
         ▼
Queue Management (based on operation type)
         ▼
Thread Completion or Continuation
```

### Memory Integration Flow

```text
Symbol Declaration (SymDeclareInstruction)
         ▼
Symbol Table Entry Creation
         ▼
Memory Allocation (SymbolManager)
         ▼
Value Assignment (SymAssignInstruction)
         ▼
Type Validation and Storage
         ▼
Value Retrieval (SymQueryInstruction)
         ▼
Expression Evaluation and Temporary Storage
```
