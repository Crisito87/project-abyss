# Instalação · Português Brasileiro 1.0

Use uma cópia própria do disco japonês *Aquanaut no Kyuujitsu 2* (PlayStation, NTSC-J, SLPS-02141, lançamento de 1999). A edição ARTDINK Best Choice (SLPS-02919) só é compatível se o BIN completo coincidir com o SHA-256 abaixo. A equivalência da faixa de dados por si só é insuficiente.

1. Extraia o ZIP. Preserve o dump japonês e faça backup do cartão de memória.
2. Prepare um único BIN bruto de **229.983.264 bytes**, com as duas faixas, conforme a seção abaixo.
3. Abra o Floating IPS. Escolha **Apply Patch**, selecione `Project-Abyss-PTBR-v1.0.bps`, escolha o BIN japonês verificado e salve como `Aquanauts-Holiday-2-1.0.bin` em uma pasta à parte. No terminal, a mesma operação é `flips --apply "Project-Abyss-PTBR-v1.0.bps" "japanese.bin" "Aquanauts-Holiday-2-1.0.bin"`.
4. Confirme o SHA-256 do BIN de saída. Salve o CUE abaixo como `Aquanauts-Holiday-2-1.0.cue` ao lado dele e abra o CUE no emulador. Use estados de emulador criados com esta edição. Use uma cópia do cartão para migrar saves.

[Floating IPS](https://github.com/Sir-Walrus/Flips)

## Preparar o BIN

A entrada do BPS é o BIN completo e sem alterações. Use o BIN diretamente se ele já tiver o tamanho e o SHA-256 esperados. O programa de patch não recebe CHD, CUE, ISO de 2.048 bytes por setor ou apenas a faixa de dados.

- Para um CHD do seu próprio disco, extraia um BIN único com `chdman extractcd -i "japanese.chd" -o "japanese.cue" -ob "japanese.bin"`.
- Se o dump tiver as duas faixas separadas e ambas corresponderem aos hashes da tabela, concatene os BINs na ordem 01 e 02. No Linux ou macOS use `cat "Track 01.bin" "Track 02.bin" > "japanese.bin"`. No Prompt de Comando do Windows use `copy /b "Track 01.bin"+"Track 02.bin" "japanese.bin"`. Use os nomes reais dos seus arquivos e valide o BIN completo antes de aplicar o BPS.
- Verifique SHA-256 com `sha256sum arquivo`, `shasum -a 256 arquivo` no macOS ou `Get-FileHash arquivo -Algorithm SHA256` no PowerShell. Se o BIN completo divergir, interrompa a instalação.

## Identificação e hashes do disco japonês

| File / Arquivo | Bytes | CRC32 | MD5 | SHA-1 | SHA-256 |
|---|---:|---|---|---|---|
| Full two-track BIN / BIN completo com duas faixas | 229,983,264 | `ae39bf80` | `6670a4cbaca03329b846b8d18182f1a2` | `6fa06fb0a24ce8a27ded30a4b17c3d7dd7d6eb78` | `a713f36b00a8fc4bea9aa7113a13d96e9bfef33ca041283bf5d8401c3a84984b` |
| Track 01 / Faixa 01 · MODE2/2352 | 192,584,112 | `6238ecc9` | `caf87b12ed8641f365e1ad18a9c04c40` | `3d077b5fd3b3a2fbcf42c9f2254081fcf2778a95` | `5f40d52151647d4b4591fed8bf022df75e99adf7a8f2b0cb7c857b59a020a018` |
| Track 02 / Faixa 02 · CD audio | 37,399,152 | `bbdd6515` | `a4c4724af6c154aef24da4b2e152b3c4` | `f8e38e1ea1294d12e267e0a01f3553ff0fc17537` | `09d9237b71348e8bc480529bf9f798fa1a05361634f8df31ff5ef42a42f3405b` |

## Hashes desta edição

| Arquivo | SHA-256 |
|---|---|
| BPS Português Brasileiro 1.0 | `64ae59853e5ec7413430074085bd064de797ac9bec270490dcd9630137150521` |
| BIN resultante Português Brasileiro 1.0 | `9a9d0d7ab97f18baf004a81bdb3ef475d2ea03db37df9606c25bb4ba1d4fd597` |

[SHA-256 dos ZIPs publicados](https://github.com/Crisito87/project-abyss/releases/download/v1.0/SHA256SUMS)

## CUE da imagem localizada

```cue
FILE "Aquanauts-Holiday-2-1.0.bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
  TRACK 02 AUDIO
    INDEX 00 18:11:56
    INDEX 01 18:13:56
```

A versão inglesa tem seu próprio BPS e parte do mesmo BIN japonês. Para ter os dois idiomas, aplique cada patch a uma cópia separada do original.
