# Build Linux e AppImage

Este documento registra o procedimento usado para compilar o GitHub Desktop no
Linux e gerar um AppImage.

## Ambiente usado

- Sistema: Linux x86_64
- Node.js: `v26.13.1`
- npm: `12.2.2`
- Electron: `44.11.2`
- Arquitetura gerada: `x86_64`

## Problemas encontrados

O checkout recebido não possuía metadados Git válidos: o diretório `.git`
estava vazio. Por isso, o build não conseguia resolver o SHA do commit nem
executar a atualização dos submódulos.

Além disso, o npm 12 bloqueou scripts de instalação de dependências nativas.
Isso deixou ausentes módulos como `keytar`, `fs-admin`, notificações nativas,
`printenvz` e outros binários usados pelo aplicativo.

## Correções realizadas

1. Reinstalação das dependências com `npm ci`.
2. Aprovação dos scripts nativos necessários no `package.json` e
   `app/package.json`, usando caminhos relativos para manter o projeto portátil.
3. Recompilação dos módulos nativos contra os headers do Electron 44.11.2.
4. Restauração dos submódulos nas versões usadas pelo upstream:

   - `gemoji`: `50865e8895c54037bf06c4c1691aa925d030a59d`
   - `gitignore`: `81ceb66b6b9d32324c98fe1c51f27d2eb9451865`
   - `choosealicense.com`: `aed28f9933c9e8435c0f1d07aa563c0a830859bc`

## Compilação Linux

Com os módulos nativos e submódulos disponíveis, o build foi executado com:

```bash
CIRCLE_SHA1=0000000000000000000000000000000000000000 \
NODE_ENV=production \
npx ts-node -P script/tsconfig.json script/build.ts
```

O resultado foi gerado em:

```text
dist/desktop-linux-x64/
```

O diretório contém o executável Linux e os módulos nativos `.node` necessários.

## Geração do AppImage

Foi criada uma estrutura AppDir contendo:

- o pacote Electron Linux;
- um `AppRun` para iniciar o aplicativo;
- o arquivo `github-desktop.desktop`;
- o ícone Linux do aplicativo.

Depois, o AppImage foi gerado com `appimagetool`:

```bash
appimagetool \
  dist/GitHubDesktop.AppDir \
  dist/GitHubDesktop-3.7.1-x86_64.AppImage
```

Arquivo final:

```text
dist/GitHubDesktop-3.7.1-x86_64.AppImage
```

## Validação

O runtime do AppImage foi validado com:

```bash
./dist/GitHubDesktop-3.7.1-x86_64.AppImage --appimage-version
```

Também foi feita uma execução headless usando:

```bash
./dist/GitHubDesktop-3.7.1-x86_64.AppImage \
  --appimage-extract-and-run \
  --no-sandbox \
  --headless \
  --in-process-gpu \
  --disable-gpu-sandbox \
  --disable-gpu \
  --disable-dev-shm-usage
```

O processo permaneceu ativo até o timeout controlado. O ambiente utilizado não
possui display gráfico, portanto a validação visual da janela não foi possível.

