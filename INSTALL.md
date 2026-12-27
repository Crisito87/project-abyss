# Installation · English 1.0

Use your own copy of the Japanese *Aquanaut no Kyuujitsu 2* disc (PlayStation, NTSC-J, SLPS-02141, 1999 retail release). The ARTDINK Best Choice reprint (SLPS-02919) qualifies only if the complete BIN matches the SHA-256 below. A matching data track alone is insufficient.

1. Extract the release ZIP. Keep your Japanese dump and back up your memory card.
2. Prepare a single **229,983,264-byte** raw BIN containing both tracks, as described below.
3. Open Floating IPS. Choose **Apply Patch**, select `Project-Abyss-English-v1.0.bps`, choose the verified Japanese BIN and save the output as `Aquanauts-Holiday-2-1.0.bin` in a separate folder. From the command line the equivalent is `flips --apply "Project-Abyss-English-v1.0.bps" "japanese.bin" "Aquanauts-Holiday-2-1.0.bin"`.
4. Check the output BIN’s SHA-256. Save the CUE below as `Aquanauts-Holiday-2-1.0.cue` beside the output BIN and open the CUE in your emulator. Use emulator save states created with this edition. Use a copy of your memory card when moving saves.

[Floating IPS](https://github.com/Sir-Walrus/Flips)

## Prepare the BIN

BPS takes the complete, unmodified BIN. Use it directly if it already matches the required size and SHA-256. A CHD, CUE, 2,048-byte-per-sector ISO or data-track-only BIN is unsuitable as patch input.

- For a CHD made from your own disc, extract a single raw BIN with `chdman extractcd -i "japanese.chd" -o "japanese.cue" -ob "japanese.bin"`.
- If your dump contains separate tracks and both match the table, concatenate their BINs in track order, 01 then 02. On Linux or macOS use `cat "Track 01.bin" "Track 02.bin" > "japanese.bin"`. In Windows Command Prompt use `copy /b "Track 01.bin"+"Track 02.bin" "japanese.bin"`. Substitute your actual filenames and verify the complete BIN before patching.
- Check SHA-256 using `sha256sum file`, `shasum -a 256 file` on macOS, or `Get-FileHash file -Algorithm SHA256` in PowerShell. Stop if the complete BIN differs.

## Japanese disc identification and hashes

| File / Arquivo | Bytes | CRC32 | MD5 | SHA-1 | SHA-256 |
|---|---:|---|---|---|---|
| Full two-track BIN / BIN completo com duas faixas | 229,983,264 | `ae39bf80` | `6670a4cbaca03329b846b8d18182f1a2` | `6fa06fb0a24ce8a27ded30a4b17c3d7dd7d6eb78` | `a713f36b00a8fc4bea9aa7113a13d96e9bfef33ca041283bf5d8401c3a84984b` |
| Track 01 / Faixa 01 · MODE2/2352 | 192,584,112 | `6238ecc9` | `caf87b12ed8641f365e1ad18a9c04c40` | `3d077b5fd3b3a2fbcf42c9f2254081fcf2778a95` | `5f40d52151647d4b4591fed8bf022df75e99adf7a8f2b0cb7c857b59a020a018` |
| Track 02 / Faixa 02 · CD audio | 37,399,152 | `bbdd6515` | `a4c4724af6c154aef24da4b2e152b3c4` | `f8e38e1ea1294d12e267e0a01f3553ff0fc17537` | `09d9237b71348e8bc480529bf9f798fa1a05361634f8df31ff5ef42a42f3405b` |

## Edition hashes

| File | SHA-256 |
|---|---|
| English 1.0 BPS | `cfdf13d5ea2159b83624e6b0270d58482c62f2106380479cdc2a26b8e8e4af5a` |
| English 1.0 output BIN | `c2149f779e9d5b4127c440770b942f95cdc2d9b25da542f5247f5cc677c86387` |

[Published ZIP SHA-256 sums](https://github.com/Crisito87/project-abyss/releases/download/v1.0/SHA256SUMS)

## CUE for the localized image

```cue
FILE "Aquanauts-Holiday-2-1.0.bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
  TRACK 02 AUDIO
    INDEX 00 18:11:56
    INDEX 01 18:13:56
```

Brazilian Portuguese has its own BPS patch and starts from the same Japanese BIN. Apply each patch to a separate original copy to install both editions.
