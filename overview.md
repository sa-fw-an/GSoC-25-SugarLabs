# Project Overview and Goals
<!--markdownlint-disable-->
## Background

Music Blocks is an open-source visual programming tool that revolutionizes how kids learn coding by combining it with music creation. As part of Sugar Labs' educational software ecosystem, Music Blocks allows children to create music through drag-and-drop visual blocks, making programming concepts accessible and engaging. The v4 rewrite represents a complete architectural overhaul, prioritizing modularity, performance, and extensibility.

My GSoC project tackled the most critical component: the program execution engine. This engine is responsible for transforming visual blocks into executable code, managing concurrent execution of musical elements, and providing the runtime infrastructure that makes Music Blocks programs come alive. The original work-in-progress in the musicblocks-v4-lib repository had architectural limitations that needed fundamental redesign.

The scope of my work focused on three interconnected modules:

- **Program Module**: AST representation and compilation infrastructure
- **Runtime Module**: Concurrent execution engine with advanced memory management  
- **Testing Module**: Comprehensive validation and plugin system


## Scope and Deliverables

### Static Components (Program Module)

**AST Implementation:**

- **Expression Types**: 15+ classes including literals, operators, function calls, member access
- **Statement Types**: 10+ classes covering declarations, assignments, control flow, context operations  
- **Function Declarations**: Support for thread functions (`start1`, `start2`) and custom functions
- **Music-Specific Constructs**: Context statements, sequence alters, declarative contexts

**Compilation Infrastructure:**

- **Compiler Class**: Main orchestrator for AST-to-IR conversion
- **Parser Integration**: Comprehensive AST validation and IR generation
- **Basic Block Management**: Efficient control flow representation
- **Symbol Resolution**: Integration with symbol table during compilation

### Dynamic Components (Runtime Module)

**Execution Engine:**

- **Four-Queue Scheduler**: Specialized queues for different blocking operation types
  - Run Queue: Threads ready for immediate execution
  - Wait Queue: Time-based delays with precise timing
  - I/O Queue: Non-blocking I/O operations with retry mechanisms
  - Event Queue: Event-driven execution with timeout handling

**IR Interpreter:**

- **Complete Instruction Set**: 6 instruction types covering all execution scenarios
  - `SymDeclareInstruction`: Symbol declaration and initialization
  - `SymAssignInstruction`: Value assignment with complex expression support
  - `SymQueryInstruction`: Symbol value retrieval for expressions
  - `CallInstruction`: Function calls with parameter passing and blocking detection
  - `JumpInstruction`: Unconditional control flow transfer
  - `CompareJumpInstruction`: Conditional branching with comparison operations

**Memory Management:**

- **Symbol Manager**: Unified interface for symbol table and memory operations
- **Access Control**: Context-aware permissions preventing unauthorized modifications
- **Thread Safety**: Concurrent access to shared resources with proper isolation
- **Scope Management**: Hierarchical symbol resolution with automatic cleanup

### Testing and Validation (Testing Module)

**Test Infrastructure:**

- **68+ Test Files**: Comprehensive coverage across all modules and integration points
- **293 Individual Tests**: Unit, integration, and end-to-end validation scenarios
- **Performance Benchmarks**: Timing accuracy tests with tolerance validation
- **Concurrency Tests**: Multi-threaded execution with queue behavior verification

**Plugin System:**

- **Music Blocks Functions**: 40+ function implementations across four categories:
  - Audio Functions: `playNote`, `setKey`, `setMasterVolume`
  - Movement Functions: `forward`, `right`, `left`
  - System Functions: `clear`, `scalarStep`, `onNoteDo`
  - Context Functions: Dynamic generation for any context parameter


## Timeline and Milestones

The 12-week GSoC period was structured around iterative development with continuous mentor feedback:

**Weeks 1-3**: Architecture design and AST implementation
**Weeks 4-6**: Compilation infrastructure and basic interpreter
**Weeks 7-9**: Advanced runtime features and concurrency
**Weeks 10-12**: Plugin system, comprehensive testing.

Each milestone included collaborative review sessions with mentors, ensuring alignment with educational objectives and technical requirements.

