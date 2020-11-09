Installation: Dependencies: CMake
<br>
Navigate to root directory and delete the build directory if it exists
<ol>
<li><code>mkdir build</code>
<li><code>cd build</code>
<li><code>cmake ..</code>
<li><code>cmake --build .</code>
</ol>
Go into the build directory and into debug or release. Create an asm file or a cim file and load it into the compiler / assembler and it will output a binary block. That code can be run as bytecode in the Emulator.