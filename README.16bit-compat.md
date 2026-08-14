# macOS 16-bit translation compatibility (winevdm/OTVDM on new-wow64)

This fork carries a small set of changes that let a **16-bit-code translator**
(e.g. [winevdm/OTVDM](https://github.com/otya128/winevdm)) run on the macOS,
new-wow64, Rosetta wine build. Wine's own Win16 support does not run on that
platform, so these were surfaced *through* such a translator rather than by
wine itself.

The changes are deliberately split into a **half-fix / half-extension** shape so
they carry no risk for ordinary wine:

## Fix (always on — provably inert for normal code)

| Change | Why it is inert without a 16-bit translator |
|---|---|
| `wow64cpu`: preserve non-flat `ds`/`es`/`fs` across the 32↔64 syscall boundary | For flat 32-bit code `ds==es==ss==0x2b`; the extra moves just copy already-flat selectors. Only non-flat selectors (16-bit LDT) are affected. |
| `imm32`: ignore a non-pointer `client_imm` in `get_thread_coinit_spy` | A real `coinit_spy` is a heap allocation (≥ 0x10000); the guard only rejects values that could never be a valid pointer, so it never changes a valid path. |

These need no opt-in and are candidates for upstream on correctness grounds.

## Extension (opt-in — `WINE_16BIT_COMPAT`)

| Change | Behaviour |
|---|---|
| `ntdll`: reflect a fault raised inside a kernel callback to the outer SEH frame instead of swallowing it | Required so a translator's own guest-fault handler runs, and to avoid a new-wow64 livelock. This *does* change callback-fault handling, so it is gated. |

Set `WINE_16BIT_COMPAT=1` in the translator's prefix to enable it. **Unset (the
default) reproduces upstream wine byte-for-byte** for this path.

## Not upstream material

A `winemac` present-coalescing knob (`MACDRV_COALESCE=<ms>`) also lives in this
line. It is a per-app cosmetic timing workaround for an intermediate-frame
"white flash", **not** a fix for a winemac defect (the compositor faithfully
presents whatever surface state the app leaves), and should stay in the
packaging layer rather than being proposed upstream.
