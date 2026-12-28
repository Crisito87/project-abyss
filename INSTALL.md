# Installation · English 1.0

Use your own copy of the Japanese *Aquanaut no Kyuujitsu 2* disc (PlayStation, NTSC-J, SLPS-02141, 1999 retail release). The ARTDINK Best Choice reprint (SLPS-02919) qualifies only if the complete BIN matches the SHA-256 below. A matching data track alone is insufficient.

## Quick installation

[**BPS (ZIP)**](https://github.com/Crisito87/project-abyss/releases/download/v1.0/Project-Abyss-English-v1.0.zip) · [**xdelta3/VCDIFF**](https://github.com/Crisito87/project-abyss/releases/download/v1.0/Project-Abyss-English-v1.0.xdelta) · [SHA-256](https://github.com/Crisito87/project-abyss/releases/download/v1.0/Project-Abyss-English-v1.0_SHA256SUMS.txt)

Choose **one** patch. Both produce the same complete image, byte for byte.

1. Back up your saves. Locate the complete Japanese BIN with both tracks (229,983,264 bytes). Use a **copy** of that file for patching. Keep the original safe.
2. Create an empty folder for the translation. Copy the CUE into it without renaming anything.
3. Check the original file and download against the SHA-256 values below. For example, on Windows with 7-Zip installed, right-click the file and choose **7-Zip → CRC SHA → SHA-256**. Stop if a value differs and check the edition.

### Option 1 · BPS with Floating IPS

Download and extract the ZIP. Open [Floating IPS](https://github.com/Sir-Walrus/Flips/releases/latest) and choose **Apply Patch**. Select `Project-Abyss-English-v1.0.bps`, then the copy of the Japanese BIN. Save the result in the translation folder under the original BIN filename.

### Option 2 · xdelta3 with Delta Patcher

Download `Project-Abyss-English-v1.0.xdelta`. In [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases/latest), select the copy of the Japanese BIN under **Original file** and the `.xdelta` under **XDelta patch**. Enable **Backup original file** and keep **Checksum validation** on. Click **Apply patch**. Move the BIN with `PATCHED` in its name to the translation folder and rename it to the original BIN filename.

### Final check

Verify the translated BIN's SHA-256, then open the **CUE** in the translation folder. Keeping the original filenames lets you use the CUE without editing it.

For separate tracks, prepare the combined BIN first. Use the single-file CUE below instead of a multi-file CUE. If your combined BIN has no CUE, use the sample at the end of this page and match the quoted filename.

| File | SHA-256 |
|---|---|
| The complete Japanese BIN with both tracks (229,983,264 bytes) | `a713f36b00a8fc4bea9aa7113a13d96e9bfef33ca041283bf5d8401c3a84984b` |
| ZIP | `057dc8092887b84869931374858b36f868013ed821c648f6cf850dc89f7ec594` |
| BPS | `cfdf13d5ea2159b83624e6b0270d58482c62f2106380479cdc2a26b8e8e4af5a` |
| xdelta3 | `33f1cc18ab2e37bb293efc11f7428efa05a4b569f2d4e6cf29ac07cfbc2351b8` |
| Translated BIN | `c2149f779e9d5b4127c440770b942f95cdc2d9b25da542f5247f5cc677c86387` |

## Prepare the BIN

Both patches take the complete, unmodified BIN. Use it directly if it already matches the required size and SHA-256. A CHD, CUE, 2,048-byte-per-sector ISO or data-track-only BIN is unsuitable as patch input.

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

Example for a renamed BIN. Match the quoted name to your file.

```cue
FILE "Aquanauts-Holiday-2-1.0.bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
  TRACK 02 AUDIO
    INDEX 00 18:11:56
    INDEX 01 18:13:56
```

Brazilian Portuguese has its own patches and starts from the same Japanese BIN. Apply each patch to a separate original copy to install both editions.
