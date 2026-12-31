# Instalação · Português Brasileiro 1.0.1

Use uma cópia própria do disco japonês *Aquanaut no Kyuujitsu 2* (PlayStation, NTSC-J, SLPS-02141, lançamento de 1999). A edição ARTDINK Best Choice (SLPS-02919) só é compatível se o BIN completo coincidir com o SHA-256 abaixo. A equivalência da faixa de dados por si só é insuficiente.

**Já joga a versão 1.0?** Recomece a instalação com o BIN japonês original. Guarde a pasta anterior e faça backup do cartão de memória. Você pode continuar a partida pelo cartão. Estados salvos pelo emulador devem ficar com a versão que os criou.

## Instalação rápida

[**BPS (ZIP)**](https://github.com/Crisito87/project-abyss/releases/download/ptbr-v1.0.1/Project-Abyss-PTBR-v1.0.1.zip) · [**xdelta3/VCDIFF**](https://github.com/Crisito87/project-abyss/releases/download/ptbr-v1.0.1/Project-Abyss-PTBR-v1.0.1.xdelta) · [SHA-256](https://github.com/Crisito87/project-abyss/releases/download/ptbr-v1.0.1/Project-Abyss-PTBR-v1.0.1_SHA256SUMS.txt)

Escolha **um** patch. Os dois geram a mesma imagem completa, byte por byte.

1. Faça uma cópia de segurança dos saves. Separe o BIN japonês completo com as duas faixas (229.983.264 bytes). Use uma **cópia** desse arquivo para aplicar o patch. Deixe o original intacto.
2. Crie uma pasta vazia para a tradução e copie para ela o CUE. Mantenha os nomes originais.
3. Confira o SHA-256 da origem e do download na tabela. No Windows, por exemplo, clique com o botão direito no arquivo e escolha **7-Zip → CRC SHA → SHA-256** com o 7-Zip instalado. Se algum valor divergir, pare e confira a edição.

### Opção 1 · BPS com Floating IPS

Extraia o arquivo .bps do ZIP. Abra o [Floating IPS](https://github.com/Sir-Walrus/Flips/releases/latest) e clique em **Apply Patch**. Escolha `Project-Abyss-PTBR-v1.0.1.bps` e depois a cópia do BIN japonês. Salve o resultado na pasta da tradução com o mesmo nome do BIN original.

### Opção 2 · xdelta3 com Delta Patcher

Use o arquivo `Project-Abyss-PTBR-v1.0.1.xdelta`. No [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases/latest), selecione a cópia do BIN japonês em **Original file** e o arquivo `.xdelta` em **XDelta patch**. Ative **Backup original file** e mantenha **Checksum validation** marcada. Clique em **Apply patch**. Mova o BIN com `PATCHED` no nome para a pasta da tradução e dê a ele o nome do BIN original.

### Conferência final

Confira o SHA-256 do BIN traduzido. Se coincidir, abra o **CUE** da pasta da tradução. Mantendo os nomes originais, você pode usar o CUE sem editá-lo. Guarde cada idioma em uma pasta separada.

Se as faixas estiverem separadas, junte-as antes de aplicar o patch. Use o CUE de arquivo único abaixo no lugar do CUE de múltiplos arquivos. Para um BIN único sem CUE, use o modelo no fim desta página e ajuste o nome entre aspas.

| Arquivo | SHA-256 |
|---|---|
| O BIN japonês completo com as duas faixas (229.983.264 bytes) | `a713f36b00a8fc4bea9aa7113a13d96e9bfef33ca041283bf5d8401c3a84984b` |
| ZIP | `bff818dc68c0c3b3c10e37ac3c136fda8aaf222c113c0104edd252898e932e1a` |
| BPS | `fde5c1e2f43791b5bbd2e0b1e8127dd3fbc337060e0edd647e13414471eb2b8f` |
| xdelta3 | `c3343e5dedd581d8aaa9489551868a8f94c1e4af97b0f149142e1a9d174d3af1` |
| BIN traduzido | `54ec4539a29bdab5b1eee4a085fe27a056d4e78963e98c4fa0c20e48de0563a8` |

## Preparar o BIN

A entrada dos dois patches é o BIN completo e sem alterações. Use o BIN diretamente se ele já tiver o tamanho e o SHA-256 esperados. O programa de patch não recebe CHD, CUE, ISO de 2.048 bytes por setor ou apenas a faixa de dados.

- Para um CHD do seu próprio disco, extraia um BIN único com `chdman extractcd -i "japanese.chd" -o "japanese.cue" -ob "japanese.bin"`.
- Se o dump tiver as duas faixas separadas e ambas corresponderem aos hashes da tabela, concatene os BINs na ordem 01 e 02. No Linux ou macOS use `cat "Track 01.bin" "Track 02.bin" > "japanese.bin"`. No Prompt de Comando do Windows use `copy /b "Track 01.bin"+"Track 02.bin" "japanese.bin"`. Use os nomes reais dos seus arquivos e valide o BIN completo antes de aplicar o patch.
- Verifique SHA-256 com `sha256sum arquivo`, `shasum -a 256 arquivo` no macOS ou `Get-FileHash arquivo -Algorithm SHA256` no PowerShell. Se o BIN completo divergir, interrompa a instalação.

## Identificação e hashes do disco japonês

| File / Arquivo | Bytes | CRC32 | MD5 | SHA-1 | SHA-256 |
|---|---:|---|---|---|---|
| Full two-track BIN / BIN completo com duas faixas | 229,983,264 | `ae39bf80` | `6670a4cbaca03329b846b8d18182f1a2` | `6fa06fb0a24ce8a27ded30a4b17c3d7dd7d6eb78` | `a713f36b00a8fc4bea9aa7113a13d96e9bfef33ca041283bf5d8401c3a84984b` |
| Track 01 / Faixa 01 · MODE2/2352 | 192,584,112 | `6238ecc9` | `caf87b12ed8641f365e1ad18a9c04c40` | `3d077b5fd3b3a2fbcf42c9f2254081fcf2778a95` | `5f40d52151647d4b4591fed8bf022df75e99adf7a8f2b0cb7c857b59a020a018` |
| Track 02 / Faixa 02 · CD audio | 37,399,152 | `bbdd6515` | `a4c4724af6c154aef24da4b2e152b3c4` | `f8e38e1ea1294d12e267e0a01f3553ff0fc17537` | `09d9237b71348e8bc480529bf9f798fa1a05361634f8df31ff5ef42a42f3405b` |

## CUE da imagem localizada

Exemplo para quem renomeou o BIN. Ajuste o nome entre aspas.

```cue
FILE "Project-Abyss-PTBR-v1.0.1.bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
  TRACK 02 AUDIO
    INDEX 00 18:11:56
    INDEX 01 18:13:56
```

A versão inglesa tem seus próprios patches e parte do mesmo BIN japonês. Para ter os dois idiomas, aplique cada patch a uma cópia separada do original.
