Security models say what a system must enforce, and these are the capabilities built into hardware and software that actually enforce it. They are the implementation counterpart to [[Security Model Fundamentals]] and the mechanisms in [[Techniques for Ensuring CIA]].

## Memory Protection

Memory is shared by every process, so the system has to stop one from reading or corrupting another, or the operating system itself. It is the implementation of the **bounds** and **isolation** ideas in [[Techniques for Ensuring CIA]], enforced by the hardware and the operating system. It has to be enforced regardless of which programs are running. Without it the typical results are instability, integrity violations between applications, local denial of service, and information disclosure between processes. It rests on two mechanisms:

- **Process isolation.** The OS gives each process its own **virtual address space**, so it cannot even name another process's memory, and processes communicate only through controlled channels (inter-process communication). **Object encapsulation** (an object's data is reached only through its interface) and **time multiplexing** (shared resources such as the processor are used in turns, with leftovers cleaned up between) support it.
- **Hardware segmentation.** The same separation enforced by the hardware: memory is divided into **segments**, and the hardware stops a process from touching memory outside its own, above all the kernel's. It uses the base and limit values in [[Memory]], keeps kernel space and user space apart (see rings in [[Processors]]), and cannot be talked around by a software bug, which makes it stronger than software-only isolation.

## Virtualization

A hypervisor isolates virtual machines from each other, which makes it a single point of compromise: a **VM escape** breaks the isolation of everything on the host. See [[Virtualization and Hypervisors]] and [[Virtualization Security Management]].

## Trusted Platform Module (TPM)

A **TPM** is a hardware chip that acts as a **root of trust** for a device: a component whose behavior is assumed correct because everything else is built on it. It stores keys and measurements in tamper-resistant hardware. The device-encryption use and the comparison to an HSM are in [[Portable Devices and TPM]].

- **Secure and measured boot** — each boot stage is measured (hashed) and recorded, so changes to firmware or the bootloader are detectable.
- **Remote attestation** — the device can prove its measured state to another party.
- **Sealed storage** — keys and data are released only if the platform is in the expected state.
- **Key generation and protection** — keys are created and kept in hardware and never leave it.

A root of trust anchors a **chain of trust**: it verifies the first boot stage, which verifies the next, up to the OS and applications, so each link is checked by one already trusted. It is trusted without verification, because nothing underneath it can check it, so it must be small, tamper-resistant, and unchangeable by software. HSMs, secure enclaves, and the boot ROM serve the same role, and a compromise at the root undermines everything above it (see [[Firmware]] and [[Supply Chain Risk Management]]).

## Interfaces

A **constrained (restricted) interface** limits what a user can see or do to what their role permits, instead of relying only on blocking forbidden actions behind the scenes. It limits the actions of both authorized and unauthorized users. It is not authentication (verifying identity) and not auditing (tracking events).

- **Menus and shells** that offer only permitted commands, and **greyed-out or hidden** options for functions the user cannot use.
- **Database views** that expose only certain columns or rows.
- **Physical limits**, such as a keypad that allows no more than the function it was built for.

This implements least privilege at the point of use. Interfaces also include APIs, where **input validation** and authentication are what prevent a well-formed but malicious request from reaching the system.

## Fault Tolerance

**Fault tolerance** keeps a system operating through a component failure by removing **single points of failure**, which supports **availability** in the [[CIA Triad]]. It is not a backup, and the detail is in [[Fault Tolerance and High Availability]]. The *state* a system fails into is a separate question (see fail securely in [[Secure Design Principles]]).

