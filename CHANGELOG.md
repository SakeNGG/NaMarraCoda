# Changelog — NaMarra Coda

Todas as datas referem-se ao build desktop Windows.

## [1.1.4] — 2026-12-30

### Adicionado
- **Instalador Windows x64** em arquivo único (`NaMarraCoda-Setup.exe`), com extração silenciosa e suporte a `/silent`.
- Atalhos **NaMarra Coda** (Desktop e Menu Iniciar) e **NaMarra Coda CLI**.
- **Dashboard** com dados reais do banco local: tokens, projetos, tempo em foco, prompts, atividade diária, participação por modelo, projetos recentes e status de conta/integrações.
- **Sidebar de conversas** conectada ao SQLite local:
  - atualização automática a cada 5 s, ao voltar o foco e ao trocar a visibilidade;
  - exclusão de conversa com confirmação, removendo a sessão do banco e fechando a aba nativa correspondente;
  - validação da existência da sessão no banco antes de abrir;
  - estado vazio, carregando, erro com “Tentar de novo” e toast de feedback.
- **Páginas próprias** do shell: Dashboard, Área de trabalho, Projetos e histórico, Marketplace, Skills e agentes, Configurações e Suporte.
- **Marketplace embutido** com 460 itens (458 jailbreaks + 2 prompts), busca, filtros (Todos, Jailbreaks, Prompts, Ativos), ativar/desativar, usar no chat e visualizar.
- **Skills e agentes** com 4.779 skills indexadas, 28 agentes, busca, destaques e leitura do `SKILL.md`.
- **CodaRage** como estado visual do mascote, com pill `off`/`ON` no rodapé da sidebar e sprites próprios.
- **19 temas**: NaMarra (padrão), Obsidian, Sálvia, Crepúsculo, Oceano, Minimal, Terminal, Neve, Sakura, Oceano Vivo, Fogo, Infinity Matrix, Obsidian Violet, Cyber Cyan, Emerald Matrix, Amber Gold, Crimson Velvet, Midnight Cobalt e Graphite Studio.
- Página de **Suporte** com versão, caminhos e diagnóstico local.

### Alterado
- **Tema NaMarra** definido como padrão obrigatório (`namarra`): fundo `#050505`, superfícies `#0A0E0C`/`#101713`/`#151F1A`, verde `#65F044`/`#9AFF20`.
- Sidebar própria recolhível: 248 px expandida, 68 px recolhida.
- Identidade visual do app: marca **NaMarra Coda**, capivara **Marrento** e padrão dark-first em toda a interface.
- Cabeçalhos, cards, KPIs, gráfico de atividades, tabelas e estados (skeleton, vazio, erro) redesenhados no shell.

### Corrigido
- Conversa excluída não deixa mais aba nativa órfã exibindo “Esta sessão não encontrada”.
- Excluir a sessão ativa encerra a aba correspondente e o app volta ao estado limpo sem erro ao reiniciar.
- Lista de conversas reflete imediatamente exclusões e arquivamentos feitos em outro lugar.
- Abrir conversa removida mostra toast “Essa conversa foi excluída.” e não tenta abrir a aba.

### Removido
- Controle **DITADO** da interface.
- Tema **Sakura** como padrão de instalação (permanece apenas como tema alternativo opcional).
- Dados de exemplo/mock no Dashboard: números exibidos vêm do banco local.

### Distribuição
- Instalador: `NaMarraCoda-Setup.exe` — 644.975.104 bytes.
- SHA-256: `E2D2EF233B8DF0ED09FC6EAA268700AF80CF9534792D2C646F119A07889D971D`.
- Requisitos: Windows 10/11 x64, 2 GB livres recomendados, 4 GB de RAM (8 GB recomendados).
