# CHERIoT-SAFE Development Platform

CHERIOT-SAFE is a development platform for the CHERIOT RISCV core. It consists


# Reason For CHERIoT
The CHERI Capability Hardware Enhanced RISC Instructions on a Chip (CHERIoT) CPU is a research project that aims to enhance security in computer systems. The CHERIoT CPU uses a capability-based security model that provides fine-grained memory protection and reduces the risk of security vulnerabilities such as buffer overflows and data leakage. This is achieved by using capabilities, which are unforgeable tokens that represent a specific permission to access a resource. The CHERIoT CPU also supports compartmentalization, which allows multiple applications to run in isolated compartments with restricted access to memory and other resources. In addition, the CHERIoT CPU uses a tagged memory architecture that ensures that each memory access is checked against the capabilities associated with the memory block, preventing unauthorized access. These features make the CHERIoT CPU a promising technology for enhancing security in computer systems and protecting against a wide range of security threats. Please follow the link below to learn more.


[CHERIoT: Rethinking Security for low-cost embedded systems](https://www.microsoft.com/en-us/research/publication/cheriot-rethinking-security-for-low-cost-embedded-systems/)

Also please view the video in the link below to get a overview of CHERIoT capabilities.

[CHERIoT A New Hopw](https://www.youtube.com/watch?v=dH7QUdXeVrI)

# Source Code
The CHERI Capability Hardware Enhanced RISC Instructions on a Chip (CHERIoT) source directory on GitHub is a repository that contains the source code and documentation for the CHERIoT CPU project. The repository includes the CHERIoT processor design, the CHERI Clang compiler, and the CHERI runtime libraries. The source code is written in C++, C, and Assembly language, and is available under the BSD 2-Clause License. In addition to the source code, the repository contains detailed documentation and tutorials on how to build and use the CHERIoT CPU, as well as research papers and presentations related to the project. The CHERIoT source directory on GitHub is a valuable resource for researchers and developers who are interested in understanding and contributing to the development of the CHERIoT CPU and its associated software tools. The source for this core is located at the following link.

[CHERIoT Source](https://github.com/microsoft/CherIoT-ibex)

# Clang Compiler

The cheriot clang compiler is a customized version of the LLVM Clang compiler that supports the CHERI instruction set architecture. The compiler is designed to optimize code for the CHERIoT CPU and to support the CHERI capability-based security model. The cheriot clang compiler includes a range of extensions and optimizations that enable developers to take advantage of the unique features of the CHERIoT CPU, such as fine-grained memory protection and compartmentalization. The compiler is also designed to work seamlessly with the other components of the CHERIoT-SAFE development platform, such as the runtime libraries and development tools. The cheriot clang compiler is a powerful tool for developers who are interested in building secure and efficient applications for the CHERIoT CPU. The source code for the cheriot clang compiler is available on GitHub, along with detailed documentation and tutorials on how to build and use the compiler. The GitHub repository can be found at the following link: 

[CLANG CHERIoT Compiler](https://github.com/CTSRD-CHERI/cheribuild/tree/master/clang)


