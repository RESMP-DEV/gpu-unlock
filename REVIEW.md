<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/gpu-unlock

## What matters

- gpu-unlock is a Linux kernel module combining the CMP unlocker's V67/PLM technique with UEFI pre-driver timing: it unlocks, writes the speed selectors, and performs FLR before the unmodified NVIDIA driver binds the card.
- The module does nothing unless the kernel command line opts in with `gpu_unlock.targets=`.
- GeForce and CMP GA102/GA104 PCI device IDs are accepted; professional RTX A-series, data-centre parts, and other chips are rejected.
- Every build downloads the pinned NVIDIA/CachyOS inputs over HTTPS, checks their SHA-256, and generates firmware only in the build directory and the binary package.
- The kernel module and local packaging are GPL-2.0-only; NVIDIA firmware remains under its own terms (`firmware/NOTICE.md`, `licenses/`).

## Blocking

- A change that makes the module act on a card without an opt-in `gpu_unlock.targets=` entry on the kernel command line.
- A change that adds a `softdep nvidia pre:` rule; kmod honors only the first such line and other packages' rules would silently override it.
- A change that accepts a PCI device ID outside GA102/GA104 GeForce/CMP boards.
- A change that puts NVIDIA archives or generated firmware into the `make dist` archive, the Debian source package, or the `.nosrc.rpm`.
- A change that removes the SHA-256 verification of the pinned build inputs.

## Accepted

- Warm reboots are not supported: the unlock needs a cold card, and a failed warm-boot unlock is expected to leave the card as it was.
- The SS1 speed selector `0x8` has an untested effect.
- Only GPU1, an RTX 3090 at `0000:21:00.0` on CachyOS 7.2.8-1-cachyos with NVIDIA 615.71.09, is observed; other boards and environments are unverified by design.
- A card a driver already initialised this power cycle is refused before any firmware runs.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `make arch` builds the package from the committed `HEAD` (also `make deb` and `make rpm` for the other formats).
- `make dist` produces an archive with no NVIDIA archives or generated firmware.
- `lspci -nnk -s 0000:21:00.0` shows the NVIDIA driver bound after a cold boot on the verified board.
