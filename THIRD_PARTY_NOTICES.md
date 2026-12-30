# Avisos de terceiros — NaMarra Coda

O NaMarra Coda é distribuído sob a licença MIT (ver `LICENSE`).
A montagem usa componentes de terceiros, listados abaixo com suas licenças originais preservadas.

## Base do aplicativo desktop

| Componente | Origem | Licença | Observação |
|---|---|---|---|
| LarpCode Desktop 1.1.1 | https://github.com/Tazmyan/LarpCode | MIT | Base Electron do app (`electron/` + `desktop-pkg/out`, `desktop-pkg/node_modules`). Cópia da licença em `licenses/LarpCode-LICENSE.txt` e `electron/LICENSE`. |
| Electron 44.9.1 | https://github.com/electron/electron | MIT | Runtime em `electron/` (`NaMarraCoda.exe` = electron renomeado). Avisos de Chromium em `electron/LICENSES.chromium.html`. |
| OpenCode CLI 1.1.1 | https://github.com/sst/opencode | MIT | Motor em `desktop-pkg/resources/opencode-cli.exe` (binário redistribuído pelo LarpCode). |

## Dependências Node embarcadas (`desktop-pkg/node_modules`)

| Pacote | Licença |
|---|---|
| electron-log | MIT |
| electron-updater | MIT |
| electron-context-menu | MIT |
| @zip.js/zip.js | BSD-3-Clause |
| lighthouse | Apache-2.0 |

Cada pacote mantém seu `LICENSE` dentro da própria pasta em `desktop-pkg/node_modules/<pacote>/`.

## Skills / skills packs curados (`desktop-pkg/namarra/defaults/skills`)

Os conteúdos de skills foram copiados do catálogo local do projeto e **mantêm as licenças originais** declaradas por cada autor (MIT, Apache-2.0, GPL-3.0-or-later ou termos no `LICENSE.txt` do próprio pacote). Arquivos de licença individuais permanecem dentro das respectivas pastas, por exemplo:

- `frontend-design/frontend-design/LICENSE.txt`
- `mcp-builder/LICENSE.txt`
- `mcp-builder/mcp-builder/LICENSE.txt`
- `ui-ux-pro-max/ui-ux-pro-max/data/google-font-licenses.json`

O catálogo índice (`desktop-pkg/namarra/skills-index.json`) registra o campo `license` por item quando disponível.

## Agentes, jailbreaks e temas de exemplo

`desktop-pkg/namarra/defaults/agents`, `.../jailbreaks` e `.../themes` são textos de configuração de exemplo do próprio projeto NaMarra Coda (MIT), exceto quando o arquivo declare outra origem.

## Conteúdo não embarcado

Não fazem parte deste pacote: Archive Code, ArchiveGuard/proxy, componentes GPL-3.0 do OpenCode Infinite, nem os pacotes de skills excluídos por tamanho ou por não terem `SKILL.md` na raiz.
