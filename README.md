# Flipper Zero OOK Brute Force

<p align="center">
  <img src="assets/flipper-zero-logo.png" alt="Flipper Zero artwork" width="220">
</p>

Tools and generated SubGHz `.sub` files for experimenting with fixed-code OOK (on/off keying) protocols on a Flipper Zero.

This project was inspired by CAMEbruteforcer and aims to collect as many brute-force-compatible protocols and generated files as possible.

> **Responsible use:** Only test devices and frequencies you own or are explicitly authorized to operate. This project is for educational and interoperability research; use it in accordance with local radio regulations.

## Demo

[**Watch the project demo**](assets/flipper-zero-demo.mp4)

[Download the MP4](assets/flipper-zero-demo.mp4)

## Contents

- [Demo](#demo)
- [How It Works](#how-it-works)
- [Generate the Files](#generate-the-files)
- [Search Strategy](#search-strategy)
- [Supported Protocols](#supported-protocols)
- [Supported Pagers](#supported-pagers)
- [Add a Protocol](#add-a-protocol)
- [Optimization](#optimization)
- [Timing](#timing)
- [Contributing](#contributing)

## How It Works

`flipperzero-bruteforce.py` generates `.sub` files for SubGHz protocols that use fixed OOK codes. The script can also be customized to define a protocol that is not listed here.

Each protocol is organized by split factor under `sub_files/`:

```text
sub_files/
└── PROTOCOL_NAME/
    ├── SPLIT_FACTOR/
    │   ├── <parent_file>_000.sub
    │   ├── <parent_file>_001.sub
    │   ├── ...
    │   └── <parent_file>_NNN.sub
    └── debruijn.sub
```

The directory name identifies the number of keys contained in each `.sub` file. Parent and child filenames make it possible to progressively narrow a brute-force search.

For example, `003_006.sub` in a folder with a split factor of 64 has a parent file at `128/003_006.sub`; its children are named `006_<file_id>.sub` inside the lower split-factor folders.

The `debruijn.sub` files are retained as experimental references. They attempt to approximate a de Bruijn sequence but may not work reliably for protocols that prepend or append pilot, stop, or synchronization bits.

## Generate the Files

Requirements:

- Python 3
- A Flipper Zero or another compatible way to transfer and play `.sub` files

Run:

```bash
python3 flipperzero-bruteforce.py
```

The script creates the protocol directory structure and generated `.sub` files under `sub_files/`.

## Search Strategy

For a CAME 12-bit protocol, a possible incremental workflow is:

1. Play the single file in the `4096/` folder to verify that the attack works.
2. Play the two files in the `2048/` folder to determine which half contains the correct key.
3. Play the matching child files in the `1024/` folder to narrow the search.
4. Continue moving through progressively smaller folders until reaching the `128/` folder.
5. The smallest files generally take less than 10 seconds to transmit.

To perform a finer-grained search, modify the script to generate files containing fewer keys.

## Supported Protocols

| Protocol | Frequency (MHz) | Bits | Approximate timing | Status |
|---|---:|---:|---:|---|
| CAME | 433.92 | 12 | 287 s | Tested |
| CAME | 868.35 | 12 | 287 s | Untested |
| CAME-fast | 433.92 | 12 | 224 s | Tested |
| CAME-fast | 868.35 | 12 | 224 s | Untested |
| Chamberlain | 300 | 9 | 123 s | Untested |
| Chamberlain | 315 | 9 | 123 s | Untested |
| Linear | 300 | 10 | 212 s | Tested |
| Linear | 310 | 10 | 212 s | Untested |
| NICE | 433.92 | 12 | 628 s | Untested |
| NICE | 868.35 | 12 | 628 s | Untested |
| PT-2240 | 433.92 | 24 | 800 h | Untested |
| Ansonic | 434.075 | 12 | 276 s | Untested |
| Holtek | 315 | 12 | 387 s | Untested |
| Holtek | 433.92 | 12 | 387 s | Untested |
| Holtek | 868.35 | 12 | 387 s | Untested |
| Holtek | 915 | 12 | 387 s | Untested |

## Supported Pagers

Pagers for the Italian restaurant **Spacca** are listed under `Spacca_pager`.

## Add a Protocol

Protocols are defined in `protocols` in `flipperzero-bruteforce.py`:

```python
protocols = [
    Protocol("CAME", 12, {"0": "-320 640 ", "1": "-640 320 "}, "-11520 320 "),
    Protocol("NICE", 12, {"0": "-700 1400 ", "1": "-1400 700 "}, "-25200 700 "),
    Protocol("8bit", 8, {"0": "200 -400 ", "1": "400 -200 "}),
    # Add more protocols here.
]
```

`Protocol` accepts:

| Parameter | Description |
|---|---|
| `name` | Protocol name used for the output directory. |
| `n_bits` | Number of bits in a single key. |
| `transposition_table` | Translation of `0` and `1` values into Flipper SubGHz timing data. |
| `pilot_period` | Optional recurring preamble at the beginning of each key. |
| `stop_bit` | Optional recurring pattern at the end of each key. |
| `frequency` | Working frequency; defaults to 433.92 MHz. |
| `repetition` | Number of transmissions sent for each key. |

## Optimization

Testing with CAME 12-bit showed that the pulse ratio can remain stable when a shorter pulse duration is used:

- Short pulse: `x`
- Long pulse: `2x`
- Pilot period: approximately `36x`

Reducing the original CAME pulse from 320 microseconds to 250 microseconds shortened the example brute force from about 287 seconds to 224 seconds:

```python
protocols = [
    # Original CAME
    Protocol("CAME", 12, {"0": "-320 640 ", "1": "-640 320 "}, "-11520 320 "),

    # Shorter CAME
    Protocol("CAME", 12, {"0": "-250 500 ", "1": "-500 250 "}, "-9000 250 "),
]
```

Other experiments produced these results:

| Change | Result |
|---|---|
| Combining two 12-bit codes | Failed |
| Adding or removing 1 bit at the beginning or end | Failed |
| Sending only the first pilot signal | Failed |
| Removing the pilot signal between repetitions | Failed |
| Removing half a bit from the end | Failed |
| Reducing pulse length while preserving the ratio | Successful |

## Timing

Approximate transmission time can be calculated as:

```text
(pilot_period + n_bits * bit_period) * repetition * 2^n_bits
```

For the shorter CAME configuration:

```text
[(9000 + 250) + 12 * (250 + 500)] * 3 * 2^12
= 224,256,000 microseconds
≈ 224 seconds
```

## Contributing

Contributions are welcome. Useful additions include:

- Protocol definitions and timing data
- Verified test results
- Generated `.sub` files
- Documentation and usage improvements
- Bug fixes and script compatibility updates

Before contributing a protocol, verify that you are authorized to test and transmit on the relevant device and frequency.