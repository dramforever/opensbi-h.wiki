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

# Instruction emulation, a primer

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

# What needs to be emulated?

To emulate the hypervisor extension is mostly a hart-local job. We would need
to:

- Implement some state to keep track of current `V` bit (to tell between
  HS/U-mode and VS/VU-mode), as well as hypervisor state.
- Implement two-stage address translation in software. We need to implement the
  translation algorithm and store the result in a sort of 'cache' called a
  shadow page table so that memory accesses are still fast.
- Implement missing instructions, namely hypervisor fence (`hfence.*`) and
  hypervisor load/store (`{hlv,hsv}.*`)
- (TODO) Implement interrupts and preemption.

# Emulating privilege mode CSR accesses

Firstly, both HS-mode and VS-mode run in S-mode according to the hardware. The
`V` bit is tracked in software only.

On switching between `V = 0` and `V = 1`, the visible S-mode CSRs swap between
`s*` and `vs*`. For most S-mode CSRs this is implemented by keeping a back copy
of the currently invisible S-mode CSRs. In addition, the hypervisor CSRs `h*`
are recorded in M-mode memory and accesses to it are completely emulated.

The `sbi_trap_redirect` function has been extended to handle exceptions going
from VS-mode to HS-mode to fill in the emulated `h*` CSRs.

# Emulating virtual memory

The hypervisor extension adds support for new two-stage translation schemes,
where after the guest page table maps guest virtual addresses to guest physical
addresses, an additional page table translate guest physical addresses to
(actual) physical addresses.

Since we're emulating the hypervisor extension, two-stage address translation is
unavailable. Therefore, we have to use a technique called 'shadow page tables'.
In emulated-VS-mode, `mstatus.TVM` is set to `1`, in which case `sfence.vma` and
CSR `satp` raise illegal instruction exceptions, which are trapped in M-mode.
M-mode software can reserve an area of memory and write the real `satp` with an
address of its own, and save the `vsatp` value. The area that the real `satp`
points to is the shadow page table.

Initially, even though the guest operating system may have populated what it
thought was `vsatp` with the address of its page table, and has populated
entries in it, the shadow page table is empty and is what is used for address
translation. Therefore, any access would raise a page fault exception. In fact,
the first instruction after the (emulated) `csrw satp, rs1` would raise an
instruction page fault.

It is possible to not delegate the page fault exceptions to S-mode and handle it
in M-mode first. M-mode would implement, in software, the two-stage translation
algorithms to see what physical addresses the guest virtual address would map
to, based on the page tables pointed to by `hgatp` and `vsatp`.

If the access, in fact, has the correct permissions for *both* levels of address
translation, we know the permissions of the entire page containing the guest
virtual address, and the physical address it would map to. We can add this page
entry to the shadow page table and return to retry the access, which should now
be successful. In this regard, the shadow page table can be thought of as a
software-managed translation lookaside buffer (TLB).

If the access has incorrect permisions, then we raise an appropriate exception
based on the access type (load, store, fetch) and which level to blame (page
fault, guest-page fault).

Some interesting cases include where the G-stage page table maps a page
read-only, but VS-stage maps it read-write. In this case, it's probably the
hypervisor keeping track of dirty pages, and a guest-page fault should be
raised.

## RISC-V PTW Abstraction

We can abstract over the different address translation schemes using a structure
to describe the translation process:

```c
typedef sbi_pte_t (*sbi_load_pte_func)(sbi_addr_t addr,
                                       const struct sbi_ptw_csr *csr,
                                       struct sbi_trap_info *trap);

struct sbi_ptw_mode {
  /** Function to load PTE based on address */
  sbi_load_pte_func load_pte;

  /** Is the address sign-extended? */
  bool addr_signed;

  /**
   * Number of address bits in each segment, starting LSB first, with the
   * number of bits in a page offset, then number of bits for each level,
   * then a terminating 0.
   */
  char parts[8];
};
```

Currently only the two basic translation schemes are implemented, namely Sv39
and Sv39x4:

```c
static struct sbi_ptw_mode sbi_ptw_sv39x4 = { .load_pte    = sbi_load_pte_pa,
                                              .addr_signed = false,
                                              .parts       = { 12, 9, 9, 11, 0 } };

static struct sbi_ptw_mode sbi_ptw_sv39 = { .load_pte    = sbi_load_pte_gpa,
                                            .addr_signed = true,
                                            .parts       = { 12, 9, 9, 9, 0 } };
```

A generic PTW algorithm is implemented that reads this struct and the page table
to do address translation:

```c
/**
 * Perform a page table based virtual address translation.
 *
 * Returned trap cause is 'load page fault' for all page table related faults.
 * Caller should convert it to the original access type, and possibly convert
 * page faults to guest-page faults.
 *
 * @param addr Address to translate
 * @param pt_root Root node address of the page table
 * @param csr Relevant CSR state for this translation
 * @param mode Mode to use for this translation
 * @param out Physical address region info for successful translation
 * @param trap Trap info for unsuccessful translation
 * @return Zero if successful, non-zero if unsuccessful
 */
static int sbi_pt_walk(sbi_addr_t addr, sbi_addr_t pt_root,
		       const struct sbi_ptw_csr *csr,
		       const struct sbi_ptw_mode *mode, struct sbi_ptw_out *out,
		       struct sbi_trap_info *trap)
```

## Shadow page table space allocation

To manage shadow page table space allocation, currently a very simple scheme is
used: We reserve a space for the page table nodes, and if we run out, we clear
out the entire shadow page table, do a `sfence.vma`, and start over.

## Flushing the shadow page table

Flushing the shadow page table involves the following steps:

- Deallocate all the non-root page table nodes
- Clear out the root page table node to all zeros
- `sfence.vma`

Flushing is needed in the following occasions:

- Switching between hypervisor and guest, i.e. switching between `V=0` and
  `V=1`. This is required because the two has different sets of page tables.
- Guest executes `sfence.vma`
- Hypervisor executes `hfence.{vvma.gvma}`

# Emulating hart-local interrupts

# Handling hypervisor SBI calls

The remote hypervisor fences are required by HS-mode software, but the
instructions needed aren't implemented. However, they can be simply implemented
as hart-local flushes of the shadow page table.

# TODO: Emulating the PLIC
