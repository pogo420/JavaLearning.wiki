## Pointers
* We have java compiler(system independent) which generates `.class` bytecode file.
* Inside JVM(System dependent) we have class loader with loads and validate `.class` file.
* When `.class` is validated JVM allocates memory for program execution.
   * Method area: For class, method and variables code.
   * Heap: for saving objects.
   * Java stack: For executing methods.
   * PC: Each for each method, it tracks execution flow.
   * Native stack: for c/cpp specific codes.
* JVM uses interpreter and JIT(java in time compiler) both for byte code execution.
* It decides part of code for interpreter and JIT.


   
 