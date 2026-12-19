# SX920 Keys and Pads v20 + Nord Velvet Grand XL v1

## Nord Velvet Grand XL 6.1 (standalone)

Download `SX920_Velvet_Grand_XL_v1.ppi` from the [Velvet Grand XL v1.0.0 release](https://github.com/KevinAwesomeCoding/sx920-keys-and-pads/releases/tag/v10.0.0).

- Size: 820,525,232 bytes
- SHA-256: `E82983407BDDCB25660AC01AF79030DBF6CED7EDAD7022550230229764BF3B7B`
- 66 roots; 527 normal + 527 damper stereo keybank layers in 4 active waveforms (2,108 keybanks total); 44.1 kHz 16-bit; preserves Nord Velvet Grand XL class-5 normal/damper two-voice behavior.
- Limitation: key-up release samples are not mapped; SX920 keyOffSound mapping was not identified.

## Full 48-voice Keys and Pads pack (v20)

A Yamaha PSR-SX920 expansion pack containing 48 voices (combined Keys & Pads pack).

## What changed

- **v20:** Re-exported using a **clean PSR-SX920 target**. The full 48-voice export is nearly identical to the failing v19 version; the unsupported-file installation error cannot be confirmed as fixed without testing on a keyboard.
- **Diagnostic installer:** Try `SX920_CleanTarget_Diagnostic.ppi` first through **Menu → Expansion → Pack Installation**. Back up existing expansion content first, since installation replaces it.
- If the diagnostic also fails, a fresh `PSR-SX920_InstrumentInfo.n27` exported directly from the keyboard is needed.
- Includes **v19** level balancing across all 48 voices (39 boosted, 9 reduced; gain range −9.9 dB to +18.0 dB) and the v18 combined 48-voice pack.

## Download

Download `SX920_Keys_and_Pads_CleanTarget_v20.ppi` from the [v9.0.0 release](https://github.com/KevinAwesomeCoding/sx920-keys-and-pads/releases/tag/v9.0.0).

- **Full 48-voice export:** `SX920_Keys_and_Pads_CleanTarget_v20.ppi`
  - Size: 1,906,384,828 bytes
  - SHA-256: `E3AF7F4AE2D4362C3D4ED4CB1738F08853E70B309E8FD77E767BFC8471665D64`
- **Small diagnostic installer:** `SX920_CleanTarget_Diagnostic.ppi`
  - Size: 43,601,080 bytes
  - SHA-256: `F3DB806C4E804C185423F950D4E67410BC5DBB66372B6C0AA29A398A8AF710BF`

## Install on PSR-SX920

1. Back up your instrument and any installed expansion content first.
2. Copy the PPI file to a USB flash drive.
3. Connect the drive to the keyboard's USB TO DEVICE port.
4. Open **Menu → Expansion → Pack Installation**.
5. Select the PPI file and follow the on-screen instructions. Try the small diagnostic installer first.

Installing a pack can replace existing expansion content. Back up your instrument and use Yamaha Expansion Manager to combine packs if needed.

See the [Yamaha reference manual](https://data.yamaha.com/files/download/other_assets/5/2328055/PSR-SX920_reference_manual_En_B0.pdf) for details.
