## What is Pin.
Intel's Pin is a runtime program analysis tool, it can insert instruments dynamically on an arbitrary location of the target program when it is running. It supports multiple CPU architectures(IA-32, Intel(R)64 and Intel(R)) and Operating Systems (Linux*, OS X* and Windows*). Pin provides API allows context information (such as register contents) to be passed to the injected code for observation and analysis. And pin's instrumentation is transparent to the process at run-time, the memory locations and register values are the same with or without the instrumentation.

Pin use just-in-time(JIT) compiler to instrument. This JIT compiler have local bin executable file as input instead of bytecode. Pin intercepts the execution of the first instruction of the executable, and generate new code which is almost identical to the original one. Pin will regain the control when a branch exits the sequence. Then Pin generates more code for the target branch. The generated code is kept in memory for efficiency.

## Arch
![](http://img.blog.csdn.net/20160318104746473)

When the program is executed under Pin framework, there are three components running: the program itself, Pin code and pintool code. All these share the address space but not share libs to avoid conflicts among them.
The Pin framework includes a VM, a code cache, and an instrumentation API. And VM consists of a JIT compiler, an emulator, and a dispatch. VM is used to coordinate the running of the target program. JIT compilers the binary code and instrument, while dispatch is used to put the instructs into the code cache. And emulator is for interpretation of those instructions cannot be executed directly, such as system calls.
pintool can be see as a plug for user to write instrumentation and analysis code. The Pintool registers instrumentation callback routines with Pin.

## Simple Example.
This is the simple example showed in [2], 
The goal of the example is to count the instructions of a "HelloWorld" program.

`pin -t $PINTOOL -- $HELLOWORLD`

Here is the pintool code:

`static UINT64 icount = 0;`

//define a globle variable.

```VOID docount() { icount++; }
VOID Instruction(INS ins, VOID *v)
{
    INS_InsertCall(ins, IPOINT_BEFORE, (AFUNPTR)docount, IARG_END);
}
```

define a couting function, and insert before on to each instructions.

I will bring more details in the following week.


-------------------
Xiaolan cai


## Reference
1. https://en.wikipedia.org/wiki/Pin_(computer_program)
2. https://software.intel.com/sites/landingpage/pintool/docs/97554/Pin/html/index.html
