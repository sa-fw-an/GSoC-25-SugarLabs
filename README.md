# [Music Blocks v4](https://github.com/sugarlabs/musicblocks-v4) Program Engine - GSoC 2025 Project [@SugarLabs](https://github.com/sugarlabs)
<!--markdownlint-disable-->
## Project Overview

Hi, I'm Safwan Sayeed, and this repository contains my comprehensive work for Google Summer of Code (GSoC) 2025 with Sugar Labs in [MusicBlocks v4](https://github.com/sugarlabs/musicblocks-v4). The project focused on building the complete execution engine for Music Blocks v4—a ground-up rewrite of the educational programming environment that teaches kids coding through music creation.

My contribution was implementing three core modules that together form a production-ready execution engine:

### **Program Module** (`module/program`)

- **Complete AST Implementation**: 15+ expression types, 10+ statement types, comprehensive Music Blocks constructs
- **Advanced Compiler**: AST-to-IR conversion with control flow handling, symbol management, and error detection
- **Smart Basic Block Management**: Efficient IR generation with proper jump targets and label management

### **Runtime Module** (`@module/runtime`)

- **Four-Queue Cooperative Scheduler**: Run, Wait, I/O, and Event queues for true concurrent execution
- **Complete IR Interpreter**: 6 instruction types with slice-based execution and blocking operation support
- **Advanced Memory System**: Thread-safe symbol table with access control, type safety, and scope management
- **External Function Integration**: Plugin system supporting 40+ Music Blocks functions

### **Testing Module** (`module/testing`)

- **Comprehensive Test Suite**: 68+ test files with unit, integration, and end-to-end testing
- **Plugin System**: Complete Music Blocks function implementations across Audio, Movement, System, and Context categories
- **Performance Validation**: Microsecond-precision timing tests with concurrency validation

## Key Technical Achievements

✅ **Complete AST-to-Execution Pipeline**: From visual blocks to running music programs  
✅ **True Concurrency**: Multiple threads executing simultaneously with proper timing  
✅ **Advanced Type System**: Primitives, arrays, dictionaries, enums with member expression support  
✅ **Blocking Operations**: Time-based delays, I/O operations, event handling  
✅ **Production Ready**: 293 tests, comprehensive error handling, performance optimization  

## Real-World Impact

This engine enables Music Blocks v4 to:

- Play multiple notes simultaneously with precise timing
- Handle complex programs with loops, conditionals, and functions
- Support educational features like variable manipulation and context management
- Integrate with any plugin architecture for extensibility
- Scale to complex musical compositions and visual art creation


## Architecture Overview

The execution engine follows a clean three-layer architecture:

1. **Program Layer**: AST definition and compilation to IR
2. **Runtime Layer**: Concurrent execution with scheduler and interpreter  
3. **Testing Layer**: End-to-end validation with plugin integration

**Data Flow:**

```text
Visual Blocks → AST → Compiler → IR → Scheduler → Interpreter → Plugins → Music Output
```

**Concurrency Model:**

- Each `start` function becomes a separate thread
- Four specialized queues manage different blocking types
- Cooperative multitasking with instruction-based time slicing
- Thread-safe memory and symbol management

## Technical Highlights

### Advanced AST Implementation

- **Comprehensive Node Types**: 30+ AST classes covering all Music Blocks constructs
- **Extensible Design**: Easy addition of new language features

### Concurrent Runtime Engine

- **Four-Queue Scheduler**: Specialized queues for different blocking operations
  - **Run Queue**: Ready threads for immediate execution
  - **Wait Queue**: Time-based delays with millisecond precision
  - **I/O Queue**: Non-blocking I/O operations with retry logic
  - **Event Queue**: Event-driven execution with timeout handling
- **IR Interpreter**: Complete instruction set with call stack management
- **Memory System**: Thread isolation with global variable sharing

### Plugin Architecture

- **40+ Music Blocks Mock Functions**: Audio, movement, system, and context plugins
- **Blocking Operation Support**: Automatic scheduler integration for time-based operations
- **Context Management**: Instrument, volume, and musical context handling
- **Domain Agnostic**: Generic plugin interface supporting any external function system

## Documentation

- [Project Overview and Goals](overview.md) - Background, objectives, and scope
- [Architecture and Design](architecture.md) - System design, class hierarchy, data flow
- [Conclusion and Reflections](conclusion.md) - Achievements and learnings

## Repository Structure

```text
modules/
├── program/                # AST and compilation to IR
│   ├── src/ast/            # AST node implementations
│   ├── src/compiler/       # Compilation infrastructure  
│   └── src/@types/         # Type definitions
├── runtime/                # Execution engine
│   ├── src/scheduler/      # Concurrent execution scheduler
│   ├── src/interpreter/    # IR instruction interpreter
│   └── src/execution/      # Memory and symbol management
└── testing/                # End-to-end testing and plugins
    ├── src/plugins/        # Music Blocks plugin implementations
    └── src/examples/       # Test programs and utilities
```


## Acknowledgments

Special thanks to my Mentor [Anindiya Kundu](https://github.com/meganindya) and Assisting Mentors [Walter Bender](https://github.com/walterbender) and [Devin Ullibari](https://github.com/pikurasa) at Sugar Labs for their invaluable guidance throughout this GSoC journey. This project represents months of collaborative design, iterative development, and comprehensive testing to create a production-ready execution engine for Music Blocks v4.

The work demonstrated here showcases advanced compiler design, concurrent programming, and educational software development—all aimed at making coding accessible and fun for kids worldwide through music.

Last but not the least, I would like to express my gratitude to the entire Sugar Labs community for their support and encouragement throughout this journey.

**Safwan Sayeed, Contributor in GSoC'25 [@Sugar Labs](https://github.com/sugarlabs)**
