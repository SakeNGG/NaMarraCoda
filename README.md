<div align="center">
  <img src="./screenshots/02-dashboard.png" alt="NaMarra Coda — Dashboard" width="100%" />
</div>

<h1 align="center">NaMarra Coda</h1>

<p align="center">
  <b>Ambiente desktop para conversar com IA, organizar projetos e trabalhar em PT-BR.</b><br/>
  Dark-first, offline-first, Windows 10/11 x64.
</p>

<p align="center">
  <img alt="Versão" src="https://img.shields.io/badge/vers%C3%A3o-1.1.4-65F044?style=flat-square&labelColor=050505">
  <img alt="Plataforma" src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=flat-square&labelColor=050505">
  <img alt="Idioma" src="https://img.shields.io/badge/idioma-PT--BR-9AFF20?style=flat-square&labelColor=050505">
  <img alt="Tema padrão" src="https://img.shields.io/badge/tema-NaMarra-65F044?style=flat-square&labelColor=050505">
  <a href="./LICENSE"><img alt="Licença" src="https://img.shields.io/badge/licen%C3%A7a-MIT-9DB3A5?style=flat-square&labelColor=050505"></a>
</p>

<p align="center">
  <a href="https://github.com/SakeNGG/NaMarraCoda/releases/latest"><img alt="Baixar instalador" src="https://img.shields.io/badge/BAIXAR-NaMarraCoda--Setup.exe-65F044?style=for-the-badge&logo=windows&logoColor=07130A&labelColor=050505"></a>
</p>

---

## O que é

O **NaMarra Coda** é um aplicativo desktop completo para trabalhar com modelos de IA no Windows. Ele reúne conversa, projetos, métricas reais de uso, catálogo de skills/agentes, marketplace de prompts e uma identidade visual própria — o **Marrento**, capivara dev, e o modo **CodaRage**.

A interface é 100% em português do Brasil. O tema padrão é o **NaMarra**: preto `#050505`, painéis discretos e o verde `#65F044` / `#9AFF20` usado só onde tem significado.

## Capturas de tela

| Dashboard | Área de trabalho |
|---|---|
| ![Dashboard](./screenshots/02-dashboard.png) | ![Área de trabalho](./screenshots/01-workspace.png) |

| Marketplace | Skills e agentes |
|---|---|
| ![Marketplace](./screenshots/04-marketplace.png) | ![Skills e agentes](./screenshots/05-skills.png) |

| Projetos e histórico | Configurações |
|---|---|
| ![Projetos](./screenshots/03-projetos.png) | ![Configurações](./screenshots/06-configuracoes.png) |

| Suporte |
|---|
| ![Suporte](./screenshots/07-suporte.png) |

## Recursos

- **Área de trabalho (chat)** — conversa com os modelos configurados, composer com comandos (`/`) e contexto (`@`), seleção de modelo e modos de operação.
- **Dashboard real** — tokens, projetos, tempo em foco e prompts; gráfico de atividade diária; participação por modelo; projetos recentes. Tudo lido do banco local.
- **Conversas na sidebar** — lista real das sessões, atualização automática, abertura validada e exclusão que remove a conversa do banco e fecha a aba nativa correspondente.
- **Projetos e histórico** — visão dos projetos e sessões locais, com cópia de caminho e abertura.
- **Marketplace** — catálogo embutido com **460 itens** (458 jailbreaks + 2 prompts), busca, filtros, ativar/desativar e usar no chat.
- **Skills e agentes** — **4.779 skills indexadas** e **28 agentes** prontos, com busca, leitura do `SKILL.md` e abertura de pasta.
- **CodaRage** — estado visual vermelho do Marrento, alternável pelo rodapé da sidebar; também aciona o AutoJailbreak quando ativado.
- **Temas** — **NaMarra** como padrão obrigatório + 18 temas alternativos (Obsidian, Sálvia, Crepúsculo, Oceano, Minimal, Terminal, Neve, Sakura, Oceano Vivo, Fogo, Infinity Matrix, Obsidian Violet, Cyber Cyan, Emerald Matrix, Amber Gold, Crimson Velvet, Midnight Cobalt, Graphite Studio).
- **Mascote Marrento** — sprites em pixel art com oito estados neutros + Rage, presente no logo, no perfil e na área de trabalho.
- **Suporte local** — diagnóstico de versão, caminhos e logs dentro do app.

## Download e instalação

1. Baixe o instalador na página de **[Releases](https://github.com/SakeNGG/NaMarraCoda/releases/latest)**:

   **`NaMarraCoda-Setup.exe`** — 1.235.739.648 bytes (≈ 1,15 GB)

2. Confira o SHA-256 (assinatura em [Releases](https://github.com/SakeNGG/NaMarraCoda/releases/latest)):

   ```text
   120DD634954D7A68D4F733DF110FF3017D11D4ED78328C778DD3AEF28226E3A5
   ```

3. Execute o instalador e aguarde a extração. Ao final são criados os atalhos **NaMarra Coda** (Desktop e Menu Iniciar) e **NaMarra Coda CLI**.

4. Abra o **NaMarra Coda**, configure seu provedor/modelo de IA nas configurações do app e comece pelo **Dashboard** ou pela **Área de trabalho**.

### Requisitos

| Item | Mínimo |
|---|---|
| Sistema | Windows 10 ou 11 x64 |
| Espaço em disco | 2 GB livres recomendados |
| Memória | 4 GB (8 GB recomendados) |
| Rede | Necessária apenas para os modelos/provedores que você configurar |

### Onde fica cada coisa

| Item | Caminho |
|---|---|
| Instalação | `%LOCALAPPDATA%\Programs\NaMarraCoda` |
| Atalhos | Desktop e Menu Iniciar |
| CLI | `%LOCALAPPDATA%\Programs\NaMarraCoda\shortcuts\namarra.cmd --help` |
| Perfil e dados | `%APPDATA%\ai.namarra.coda` |
| Config do motor | `%APPDATA%\ai.namarra.coda\xdg\config\opencode` |
| Logs | `%APPDATA%\ai.namarra.coda\logs` |

Mais detalhes em [`docs/INSTALACAO.md`](./docs/INSTALACAO.md) e [`docs/PRIVACIDADE.md`](./docs/PRIVACIDADE.md).

## Uso rápido

- **Dashboard** — escolha o período (7d, 14d, 30d, Tudo) e a métrica (Tokens, Mensagens, Horas).
- **Área de trabalho** — clique no perfil ou no menu lateral; escolha o modelo no chip e converse normalmente.
- **Conversas** — cada item da sidebar abre a sessão; o ícone de lixeira exclui a conversa e fecha a aba nativa.
- **Marketplace** — abra `Configurações → Marketplace`; use a busca e os filtros; “Ativar” copia o item para o config e “Usar no chat” leva ao composer.
- **Skills** — `Configurações → Skills e agentes`; busque por nome, descrição ou categoria e abra o card para ler o `SKILL.md`.
- **Tema** — `Configurações → Geral → Aparência`; o tema **NaMarra** é o padrão.
- **CodaRage** — botão no rodapé da sidebar (pill `off`/`ON`).
- **Sidebar recolhida** — botão no topo da marca; ocupa 68 px.

## Atualização

Baixe o instalador da versão mais recente em [Releases](https://github.com/SakeNGG/NaMarraCoda/releases) e execute sobre a instalação existente. Seus dados em `%APPDATA%\ai.namarra.coda` são preservados.

## Desinstalação

1. Feche o **NaMarra Coda** (incluindo processos em segundo plano do próprio app).
2. Remova a pasta `%LOCALAPPDATA%\Programs\NaMarraCoda` e os atalhos **NaMarra Coda** / **NaMarra Coda CLI**.
3. Opcionalmente, remova `%APPDATA%\ai.namarra.coda` para apagar preferências, sessões, logs e config local.

## Estrutura deste repositório

```text
NaMarraCoda/
  README.md
  CHANGELOG.md
  LICENSE
  THIRD_PARTY_NOTICES.md
  docs/
    INSTALACAO.md
    PRIVACIDADE.md
  screenshots/
```

Este repositório contém **documentação e capturas de tela do produto**. O instalador é publicado como asset na página de **Releases** — não há código-fonte neste repositório.

## Changelog

Veja [`CHANGELOG.md`](./CHANGELOG.md). Versão atual: **1.1.4** (30/12/2026).

## Licença e créditos

- **NaMarra Coda** — MIT © 2026 NaMarra Infinite. Veja [`LICENSE`](./LICENSE).
- O aplicativo utiliza componentes de terceiros sob licenças próprias (Electron, base desktop MIT, motor CLI MIT, dependências Node e catálogos de skills). Os avisos completos estão em [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) e nos arquivos de licença dos respectivos componentes dentro do instalador.

<p align="center">
  <sub>NaMarra Coda · Marrento · Capivara Dev — feito na marra, em PT-BR.</sub>
</p>
