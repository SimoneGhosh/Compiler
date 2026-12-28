# Compiler
Bytecode Compiler &amp; Virtual Machine

Architecture of virtual machine
- Why stack machine?
    - easier to understand and build than register machine
    - register machine being faster does not play big role
    - right now just have to do stack arithmetic 

- How does stack machine work, example 1 + 2?
    - translate expressions to bytecode instructions that use a stack
    1. push operands 1 and 2 on stack
    2. add
    3. push result on stack
    - this means 2 instructions types
        1. pushing onto stack
        2. adding things on stack

- Implementation of stack
    - define opcodes and how they are encoded in bytecode
    - VM decodes and execute 
    - intructions to tell VM to push on to stack

- Bytes
    - Constants are constant expressions
    - refers to expressions whose vals don't change
    - Val is determined at compile time
    - why?
        - while ints can easily be encoded and put into bytecode directly and push onto stack
        - but for string literals this causes bloat
    - what does this do?
        - don’t need to run the program to know what these expressions evaluate to
        - compiler can find them in the code and store the value they evaluate to
        - reference constants in instructions
        - when there is integer literal while compiling, evaluate, keep strack of *obj.Int by storing in memory and giving number
        - after compiling and pass instructs to VM, put constants in constant pool
    - Explanation of Opcode def
        - Each definition will have an Op prefix and the value it refers to will be determined by iota
        - iota generate increasing byte values
    - what does Make function do?
        - makes bytecode ( create a single bytecode instruction that’s made up of an Opcode and an optional number of operands)
        1. finds how long resulting instruction will be
        2. Allocate byte slice of correct length (instructionLen)
        3. Does not use lookup
            - more usable function signature
            - can use Make to easily build up bytecode instructions without having to check for errors after every call
            - risk to produce empty bte slices
        4. allocate the instruction []byte and add the Opcode as its first byte – by casting it into one
        5. iterate over defined OperandWidths
        6. take the matching element from operands and put it in the instruction (switch)
        7. after encoding operand, increase offset by width

    - ReadOperands
        - opposite of make, decodes operands
        - why is decoding ReadUint16 sep function?
            - encoding was done in function
            -  want to expose the function so it can be used directly by the VM
            -  skip the definition lookup required by ReadOperands

- compiler
    - traverse AST, find the *ast.IntegerLiteral nodes,  evaluate them by turning them into *object.Integer objects

- virtual machine = fetch-decode-execute cycle
    1. iterate through vm.instructions by incrementing the instruction pointer, ip, and fetch the current instruction by directly accessing
    vm.instructions. Turn the byte into an Opcode
    2. code.ReadUint16 function we decode the operands in the bytecode, starting with
    the byte positioned right after the opcode, at ip+1.
    3. constIndex to get to the constant in vm.constants and then push it on to the stack. vm.push checks the stack size, adding the object and incrementing the stackpointer, sp

Compiling Expressions

Conditional

- interpretor ![alt text](notes/image.png)
- compiler ![alt text](notes/image-1.png) ![alt text](notes/image-2.png)

- Problem:
    - But how do we tell the machine to either execute the one part or the other part, depending on the result of the OpGreaterThan instruction?

    - When we come across an *ast.IfExpression in the evaluator package’s Eval function, we evaluate its Condition and check the result with the isTruthy function. In case the value is truthy, we Eval the Consequence of the *ast.IfExpression. If it’s not truthy and the *ast.IfExpression has an Alternative, we Eval that instead. But if we don’t have an Alternative, we return an *object.Null.
    - All in all, implementing conditionals took us only around 50 lines of code. And the reason why it was so easy to implement was that we had the AST nodes on our hands. We could decide which side of the *ast.IfExpression to evaluate, because we had both available to us in the evaluator.
    - That’s not the case anymore. Instead of walking down the AST and executing it at the same time, we now turn the AST into bytecode and flatten it. “Flatten” because bytecode is a sequence of instructions and there are no child nodes we can choose to walk down or not.

- Solution: 
    - define two jump opcodes: one comes with a condition (“jump only if not true”) and one does not (“just jump”). They’ll both have one operand, the index of the instruction where the VM should jump to.
        - Which operand do we give this jump instruction? Where do we tell the VM to jump to? We don’t know yet. Since we haven’t compiled the consequence or the alternative branch yet, we don’t how many instructions we’re going to emit, which means we don’t know how many instructions we have to jump over

    -  back-patching: Instead of removing our c.emit(code.OpJumpNotTruthy, 9999) call, we’ll leave it exactly as it is. We won’t even change the 9999. Instead, we’ll use Position field of the c.lastInstruction again. That allows us to go back to the OpJumpNotTruthy instruction we emitted and change the 9999 into the real operand. And when do we do that? That’s the kicker, the beautiful bit. We’ll modify the operand of the OpJumpNotTruthy after we compiled the node.Consequence. At that point, we’ll know how far the VM has to jump and have the correct offset with which to replace the 9999.

Bindings 
- need one to tell the VM to bind a value to an identifier and another one to retrieve the value previously bound to an identifier
- main task when implementing bindings is to have the identifiers correctly resolve to the values they were previously bound to.
- can’t just pass around identifiers in bytecode – the operands to our opcodes are integers. 
1. How do we then represent the identifier in these new instructions?
    - seen the identifier before, we’ll reuse the previously assigned number
    - use increasing numbers, starting with 0.
2. how do we reference the value that should be bound to the identifier?
    - stack
    - push the value on to the stack and tell the VM: “now bind the topmost stack element to this identifier
3. When creating binding (assign val to name), which number to choose for identifier 
    - symbol table
        - data structure used in interpreters and compilers to associate identifiers with information
        - identifier = symbol
        - info = location, scope, prev declared, type for val
        - “define” an identifier in a given scope to associate some information with it.
        - "resolve" the identifier to this information
        -  information itself we’ll call the “symbol”
        - identifier is associated with a symbol and the symbol itself is what contains information

    - Use symbol table to associate identifiers with a scope and a unique number
        1. Associate identifiers in the global scope with a unique number
        2. Get the previously associated number for a given identifier

- two new opcodes: OpSetGlobal and OpGetGlobal
    - mechanism to associate identifiers with numbers while compiling
    - and a globals store in the VM
- 16-bit-wide operand that holds a number: the unique number we previously assigned to an identifier
- compile a let statement: emit an OpSetGlobal instruction to create a binding
- compile an identifier: emit an OpGetGlobal instruction to retrieve a value

![alt text](notes/image-3.png)
![alt text](notes/image-4.png)

- In the VM  
    - Global store: use a slice to implement the creation and retrieval of global bindings.
    - use the operands of the OpSetGlobal and OpGetGlobal instructions as indexes into it
    - Execute OpSetGlobal instruction: read in the operand, pop the topmost value off the stack and save it to the globals store at the index encoded in the operand. 
    - Execute OpGetGlobal instruction: use the operand to retrieve the value from the globals store and push it on to the stack.

Strings, Array, Hash

Functions
- Questions to be answered:
1. How to represent functions?
    Monkey functions are also first-class citizens that can be passed around and returned from other functions
2. How to represent a series of instructions that can be passed around?
3. How to get VM to execute the instructions of a finction?
4. How to get VM to return back to the instructions previously executing?
5. How to get VM to pass arguements to function?

1. How to represent functions
    - compiler trns functions -> series of monkey bytecode instructions

    Questions for representing functions
    1. Where to store series of instructions?
        - Why not pass to VM like main program, why seperate instructions: Already pass instructions of main program to VM. Do not want to mix main prgm instructions with the functions. Later would need to untagle them. 
        - Note: Monkey functions are Monkey values, functions can be bound to names, returned from other functions, passed as arguements, produced by expressions. 
        - expressions are the function literals, values produced by function literals are constant.

        - Solution: Store functions as function literals, constant values. 

    2. How to hand it to the VM?
        - Pass function literals to VM as constants, compiler them into sequences of instructions and add to compilers pool of constants. OpConstant adds compiled function to stack.

    3. How to represent the sequences of instructions, so they can be added to the constant pool and loaded on to the stack?
        -  a function object that holds bytecode instead of AST nodes (from interpreter) -> new object.CompiledFunction
        - object.CompiledFunction holds code.Instructions. Since it is an object.Object, I can add as a constant to compiler.Bytecode and load it in the VM.

2. What opcodes are needed to execute functions?
    1. Are new opcoded needed to compile 
        let fivePlusTen = fn() { 5 + 10 };
        fivePlusTen();

        do not need: opcode for function literals, as they will be compiled as *object.CompiledFunctions which are constants. And can be loaded on to VM stack with OpConstant instructions. Already know how to bind function to name.

        Need: call expressions (2nd line). This will be represented in AST by *ast.CallExpression and it will be compiled to an instruction that tells the VM to execute the function. This will be opcode called OpCall with no operands. 

        OpCall, calling convention:
        1. Put function to call on stack with OpConstant
        2. Issue OpCall that tells VM to execute the function on top of stack

    2. How to tell VM to return from a called function?
        - need to differentiate between 2 cases where VM has to return from a function
            1. function returning something (implicit or explicit)
            2. when the execution of a function ends without anything being returned

        - OpReturnValue and tells the VM to return from the function with a return value
            1. Explicit: Compile the ret statement, so ret val on top of stack, emit OpReturnValue.
            2. Implicit: return value produced by expression statement (if last)
                - earlier, made it so expression statement do not leave value with OpPop
                - How to combine clean stack and implicit returns?
            3. Return nothing: fn() {}
                - what do these functions produce? Since a function call is an expression, which produce values. 
                - return *object.Null, VM to return vm.Null if no OpReturnValue -> OpReturn tell the VM to return from current function

3. Compiling Function literals
    1. Write test ![alt text](notes/image.png)
    2. Adding scopes
        - instead of using a single slice and the two separate fields  (lastInstruction and previousInstruction) to track emitted instructions
        - bundle together in a compilation scope and use a stack of compilation scopes.

        1. enter a new scope, push new CompilationScope on scope stack
        2. While inside scope, emit method of compiler modify onl the fields od current CompilationScope
        3. done compiling function, leave scope by popping off the scope stack and putting the instructions in a new *object.CompiledFunction

        - enterScope: pushing instructions CompilationScopes on new scopes stack
        - leaveScope: popping instructions from stack

    3. Compiling scopes
        - change where emitted instructions are stored when compiling a function
        - when a new *ast.FunctionLiteral, enter a new scope by c.enterScope, then compile node.Body
        - take the just-filled slice of instructions off the stack of CompilationScopes with c.leaveScope
        - create a new *object.CompiledFunction that holds these instructions, and add to constant pool

        - implicit return value and the OpPop instruction must be replaced by an OpReturnValue instruction.
        -  fix is after the compilation of a function’s body and before leaving the scope
        - refactor lastInstructionIsPop to lastInstructionIs to  check whether the last instruction is an OpPop instruction and, if necessary, turn it into an OpReturnValue

    4. adding frames
        - Frame is a data structure that holds execution relevant info. Solution is to tie function calls and instructions together. 

        - frame has 2 fields
            1. ip  instruction pointer in this frame, for this function
            2. fn: fn points to the compiled function referenced by the frame

        - all the data used by the main loop of the VM in one place. And the frame being currently executed is the one sitting on top of the call stack

        - VM so that it not only uses frames for functions, but also treats the main program, the bytecode.Instructions, as if it were a function

        using frames
        1.  allocate frames slice and push the outermost, the “main frame”, on to it

4. Local bindings
    1. opcodes for local bindings
        - opcodes that tell the VM to create local binding and to retrieve them.
    2. compiling locals
        - compiler can distinguish between local bindings and global, locals with same name in different functions.
    3. implementing local bindings in VM
        - new stack

5. Arguements
    arguments to function calls are a special case of local binding
    - arguements are implicitly bound to names

    1. Compiling calls with args
        - questions: where to py args to the function call memory location and calling convention
            - store in stack
            - push args on stack right after the function has been pushed
        - question: how does vm know how many args on top of stack, needed for when pushing a new frame, as before the funtion should be called off stack.  How to reach the function on the stack so we can execute it?
            - give the OpCall opcode an operand that holds the number of arguments of the call.
    2. Resolving references to args
        - How do we access them while the function is executing?
            - treat as local binding, emitting OpGetLocal instructions for every reference to a function’s parameter

            - alt:add a new opcode, something like OpGetArgument, that tells the VM to push the argument on to the stack? For that we would need to give the arguments their own scope and index in the symbol table. Otherwise we wouldn’t know which opcode to emit when we come across a reference to an argument. (unnecessary because args are the same as local bindings in monkey)
    3. Args in the VM
        - Instead of simply grabbing the function off the top of the stack, we calculate its position by decoding the operand, numArgs, and subtracting it from vm.sp. The additional -1 is there because vm.sp doesn’t point to the topmost element on the stack, but the slot where the next element will be pushed.

        - why can’t the VM find arguments?  because our stack pointer is too high
            - Right before we execute a function we set basePointer to the current value of vm.sp. Then we increase vm.sp by the number of locals the function’s going to use, which gives us what we called “the hole”: N slots on the stack which we can use to store and retrieve local bindings.

            -  What makes our tests fail is that before we execute the function, we already have things on the stack we want to use as locals: the arguments of the call. And we want to access them with the same formula we use for other local bindings: basePointer plus individual local-binding index. The problem is that when we now initialize a new frame, the stack looks like this:
            ![alt text](image.png)

            - problem: We set basePointer to the current value of vm.sp after we pushed the arguments on the stack. That leads to basePointer plus the index of the local binding pointing to empty stack slots. And the result of that is that the VM gets nils instead of the arguments it wants.

            - solution: need to adjust the basePointer. We can’t just clone vm.sp anymore. But the new and correct formula for basePointer is not much harder to understand: basePointer = vm.sp - numArguments. That results in this stack layout at the start of a function call:![alt text](image-1.png)