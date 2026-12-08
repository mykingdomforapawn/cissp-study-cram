Software is the layer where most vulnerabilities are introduced, and the language, tools, and libraries chosen shape what kinds of flaws are likely and how easily they can be found.

## Language Generations

| Generation | Examples | Character |
|---|---|---|
| **1st — machine language** | Binary instructions | Executed directly by the processor, specific to one architecture |
| **2nd — assembly language** | Mnemonics for machine instructions | Still tied to the processor, converted by an **assembler** |
| **3rd — high-level languages** | C, Java, Python, C# | Portable, readable, abstract away the hardware |
| **4th — very high-level** | SQL, report generators | Describe *what* is wanted rather than how |
| **5th — natural or logic-based** | Prolog | Declare constraints and let the system solve (see [[Expert Systems]]) |

Lower-level languages give more control and more ways to cause memory errors. Higher-level languages with managed memory remove whole classes of flaw (see [[Common Architecture Flaws]] for buffer overflows).

## Compiled and Interpreted Code

- **Compiled** — a **compiler** translates the whole source into machine code (an executable) before it runs. Fast, and the distributed file is hard to read, but it is specific to a platform.
- **Interpreted** — an **interpreter** executes the source line by line at run time. Portable and easy to change, but the **source is exposed** to anyone who has the program, and it is slower.
- **Bytecode** — a hybrid: source is compiled to an intermediate form that a **virtual machine** runs (Java). Portable across platforms while keeping some separation from the source.

**Source code** is the human-readable form and the asset to protect; **object code** is the compiled result. Protecting source means access control, a repository, and sometimes **obfuscation** to make distributed code harder to reverse engineer. Obfuscation slows analysis, it does not prevent it.

## Libraries

A **library** is a body of pre-written code that applications call instead of reimplementing common functions. Libraries speed development and are often better tested than anything written in-house, but each one is **inherited risk**:

- A flaw in a widely used library is present in every application that includes it, and the developer may not know it is there.
- **Shared libraries** (DLLs, shared objects) are loaded at run time, so a replaced or tampered library changes the behaviour of every program that loads it.
- Libraries bring their own dependencies, so the real list of components is longer than the one the developer chose.

The control is knowing what is included: a **software bill of materials (SBOM)** and **software composition analysis (SCA)** that matches components against known vulnerabilities (see [[Supply Chain Risk Management]] and [[Third-Party Software and Service-Level Agreements]]).

## Development Tool Sets

- An **integrated development environment (IDE)** combines an editor, compiler or interpreter, and debugger, and increasingly includes security plug-ins that flag insecure code as it is written.
- **Debuggers** and **debug builds** are valuable to developers and dangerous in production: debug code and verbose error output leak internals (see [[Release Management and Code Repositories]]).
- **Build tools and pipelines** turn source into the deliverable, which makes them a target — whoever controls the build controls what is shipped (see [[DevOps and DevSecOps]]).
- **Static and dynamic analysis tools** find flaws before release (see [[Code Review and Static Testing]] and [[Dynamic Testing and Fuzzing]]).

The tool chain itself must be trusted, kept patched, and restricted to authorized developers.

## Key Points

- **Higher-level languages abstract the hardware** and remove classes of memory flaw; lower-level languages give control and more risk.
- **Interpreted code exposes its source; compiled code does not** (but can still be reverse engineered).
- **Every library is inherited risk.** Know your components with an SBOM and composition analysis.
- **The build tool chain is part of the attack surface.**
