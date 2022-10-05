# Introduction

> The hypervisor extension has been designed to be efficiently emulable on
> platforms that do not implement the extension, by running the hypervisor in
> S-mode and trapping into M-mode for hypervisor CSR accesses and to maintain
> shadow page tables.

At the time the OpenSBI-H project began there was no implementation of this
M-mode emulation layer. Even to date, to the best of my knowledge, no other such
emulation exists.

OpenSBI-H is a proof of concept, intending to show that instruction emulation at
the scale of the entire hypervisor extension is possible. It is however greatly
limited in efficiency and not a viable alternative for virtualization.

Currently OpenSBI-H is able to run XVisor and KVM on QEMU, and also runs KVM on
the VisionFive V1 development board. It does not yet fully implement the
hypervisor extension, but XVisor and KVM do not really depend on the
unimplemented features.

## Instruction emulation, a primer

To emulate an instruction is to present the illusion that the instruction is
implemented in a higher level execution environment, without it actually being
present in the lower level execution environment.

Such an emulation may seem impractically rare, but it's actually extremely
common: The system call instruction on RISC-V, `ecall`, never successfully
executes and instead raises an exception, just not the `Illegal instruction`
exception. From the perspective of the user program, it can be thought of as a
magical instruction with a very complex inner implementation. From the
perspective of the operating system, it can be thought of as an unimplemented
instruction that needs to be completely emulated in software.

Following this analogy, emulating an instruction in M-mode is very much like
handling a system call.

- First, we enter the trap handler with an `Illegal instruction` exception, as
  we would have through any other exception.
- We switch to the M-mode handler stack and save all general purpose registers
- If `mtval` is filled with some data, that is the instruction to emulate.
  Otherwise, we read the instruction from memory with `mstatus.MXR` temporarily
  set to `1`.
- Decode the instruction and dispatch to the appropriate functions, or re-raise
  an illegal instruction exception if there is nothing to emulate.
- When required, access register contents from the saved registers.
- Skip the emulated instruction (`mepc += instruction length`)
- Restore registers and return to original operation.

# Emulating privilege mode CSR accesses

Firstly, both HS-mode and VS-mode run in S-mode according to the hardware. The
`V` bit is tracked in software only.

On switching between `V = 0` and `V = 1`, the visible S-mode CSRs swap between `s*` and `vs*`. For most S-mode CSRs this is implemented by keeping a back copy of the currently invisible S-mode CSRs. In addition, the hypervisor CSRs `h*` are recorded in M-mode memory and accesses to it are completely emulated.

The `sbi_trap_redirect` function has been extended to handle exceptions going from VS-mode to HS-mode to fill in the emulated `h*` CSRs.

# Emulating virtual memory



# Emulating hart-local interrupts

# Handling hypervisor SBI calls

# TODO: Emulating the PLIC
