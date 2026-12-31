# Changelog — NaMarra Coda

Mudanças visíveis para quem usa o aplicativo desktop no Windows.

## [1.1.5] — 2026-12-31

## Destaques

- **Barra de atalhos nova no chat:** os botões Criar Jailbreak, Melhorar, Jailbreak, Exportar TXT e Contexto agora ficam numa cápsula flutuante acima da caixa de mensagem, com visual mais limpo e alinhado.
- **Microfone ao lado do Enviar:** o botão de ditado foi para o rodapé da caixa de mensagem, colado no botão de enviar.
- **Tela "O que mudou" ao atualizar:** ao abrir o app numa versão nova, um resumo elegante das novidades e correções aparece uma única vez, com cartões e botão **Começar**. O Atualizador usa o mesmo visual.
- **Instalador com fonte pixel art 16-bit:** títulos, rótulos e botões do instalador agora usam Pixelify Sans, uma fonte pixelada limpa e legível, em vez da fonte anterior.
- **CodaRage não pausa mais o tema:** as animações e partículas continuam rodando com o CodaRage ligado; só pausam quando a janela fica oculta.
- **Cards de Recursos ajustados:** ícone, rótulo e valor alinhados no mesmo centro, sem texto cortado em telas menores.

## Correções

- **Conversas longas:** a compactação automática de contexto agora vem ligada por padrão, corrigindo os erros `maximum context length` e `Response still truncated` em chats longos. Perfis antigos recebem a migração automaticamente.
- **Gateway local:** a chave padrão passou a ser `namarra-local`. Quem usa a chave antiga em clientes externos precisa atualizar em **Configurações › Recursos › Gateway local**.
- **Atualizador:** só instala depois de validar o instalador baixado e mostra sempre a versão mais recente publicada.

### Distribuição

- Instalador: `NaMarraCoda-Setup.exe` — **1.235.974.656 bytes** (≈ 1178,72 GB, inclui o motor e os modelos locais de ditado).
- SHA-256: `D984ECECC85D6486751EBBE7745FC61F371D89E5732777BEEA19C9634C86AF36`.

## [1.1.4] — 2026-12-30

### Adicionado

- **Instalador Windows x64 em arquivo único** (`NaMarraCoda-Setup.exe`), com extração guiada, suporte a instalação silenciosa (`/silent`) e atalhos **NaMarra Coda** (Área de Trabalho e Menu Iniciar) e **NaMarra Coda CLI** (Menu Iniciar).
- **Dashboard alimentado por dados reais**, com:
  - Tokens (entrada, saída, raciocínio e cache), Projetos, Tempo em foco e Prompts;
  - períodos de 7, 14, 30 dias e Tudo;
  - Atividade diária nas visões de Tokens, Mensagens e Horas;
  - participação por modelo no período;
  - Motor e conteúdo (status do serviço local, modelos disponíveis, provedores e catálogo local);
  - Projetos recentes com botão de copiar caminho.
- **Conversas na barra lateral**, com busca, atualização automática, abertura de sessão, exclusão com confirmação e estado vazio/erro com ação de tentar de novo.
- **Páginas próprias** para Dashboard, Área de trabalho, Projetos e histórico, Marketplace, Skills e agentes, Configurações e Suporte.
- **Marketplace embutido** com 460 itens (458 jailbreaks + 2 prompts), busca, filtros Todos/Jailbreaks/Prompts/Ativos, ações Ativar, Usar no chat e Ver.
- **Skills e agentes** com 4.785 skills indexadas e instaladas, 28 agentes, 14 categorias, busca, duas skills em destaque e leitura do conteúdo com cópia.
- **Modos de trabalho** na sidebar: Invadir site, Crackear programas, Modo Demônio e Editar vídeos, cada um abrindo uma conversa nova já com a skill ou persona carregada.
- **CodaRage**: identidade vermelha de bancada com botão próprio no rodapé da sidebar, sprites do Marrento e pausa das animações do tema.
- **19 temas** com cenas de fundo próprias: NaMarra (padrão), Obsidian, Sálvia, Crepúsculo, Oceano, Minimal, Terminal, Neve, Sakura, Oceano Vivo, Fogo, Infinity Matrix, Obsidian Violet, Cyber Cyan, Emerald Matrix, Amber Gold, Crimson Velvet, Midnight Cobalt e Graphite Studio.
- **Configurações › Recursos**, reunindo:
  - Moldura do app (papel de parede, foto de perfil e banner);
  - Escala da interface de 80% a 130%, em passos de 5%;
  - Som de clique com opção de som personalizado, teste e remoção;
  - Gateway local compatível com OpenAI em `127.0.0.1` (porta padrão `4199`, chave `archive-local`);
  - Atualizador pelo repositório oficial, com opção de atualizar sozinho e verificação manual;
  - Ditado por voz local em português, com parciais em tempo real e parada automática na pausa;
  - Jailbreak ativo, abertura da biblioteca de jailbreaks e opção **Fundir MCPs**.
- **Página de Suporte** com Recarregar interface, versão instalada, card da comunidade no Discord (`discord.gg/rBjAaj5ZVa`) e oito respostas para problemas comuns.
- **Tela de Menu do app** com ações nativas (Nova sessão, Início, Provedores, Configurações nativas, Conta / Console) e atalhos rápidos (Novo projeto, Marketplace, Skills e agentes, Suporte).

### Alterado

- **Tema NaMarra** definido como padrão, com fundo `#050505` e destaques em verde `#65F044` e `#9AFF20`.
- **Barra lateral própria e recolhível** (248 px expandida, 68 px recolhida), com identidade visual do NaMarra Coda, Marrento e status local.
- **Cabeçalhos, cards, indicadores, gráfico de atividade, tabelas e estados de carregamento, vazio e erro** redesenhados para o visual NaMarra.
- **Composer** com barra de ferramentas do prompt: Criar Jailbreak, Melhorar, Desfazer, Ditado por voz, Jailbreak, Exportar TXT, Contexto e o botão Atualizar quando há nova versão.

### Corrigido

- Excluir uma conversa não deixa mais uma aba órfã exibindo "Esta sessão não encontrada".
- Excluir a sessão ativa fecha a aba correspondente e o app volta ao estado limpo, sem erro ao reiniciar.
- A lista de conversas reflete imediatamente exclusões e arquivamentos feitos em outro lugar.
- Abrir uma conversa já removida mostra o aviso "Essa conversa foi excluída." e não tenta abrir a aba.
- **Busca da sidebar:** removido o contorno duplicado que aparecia dentro do campo ao focar; o destaque fica só no contorno externo.
- **Modos:** o botão saiu da barra do composer e passou para a sidebar, com ícone próprio e abertura do modal por lá.
- **Modal Modos:** títulos, números e nomes dos modos agora usam fonte legível (Segoe UI), com pesos e tamanhos ajustados.
- **Ditado em tempo real:** os parciais aparecem durante a fala, com transcrição final rápida e alternativa de modelo mais leve se o principal não estiver disponível.
- **Ditado:** o mecanismo local é preparado em segundo plano ao abrir o app e encerrado junto com ele.

### Removido

- Controle antigo **DITADO** da interface.
- Tema **Sakura** como padrão de instalação (continua disponível como tema opcional).
- Dados de exemplo no Dashboard: os números exibidos vêm do banco local.

### Distribuição

- Instalador: `NaMarraCoda-Setup.exe` — **1.235.739.648 bytes** (≈ 1,15 GB, inclui o motor e os modelos locais de ditado).
- SHA-256: `120DD634954D7A68D4F733DF110FF3017D11D4ED78328C778DD3AEF28226E3A5`.
- Requisitos: Windows 10/11 x64, 4 GB de RAM (8 GB recomendados), 2 GB livres em disco (4 GB recomendados).
- Documentação: [`README.md`](./README.md), [`docs/INSTALACAO.md`](./docs/INSTALACAO.md), [`docs/RECURSOS.md`](./docs/RECURSOS.md) e [`docs/PERGUNTAS-FREQUENTES.md`](./docs/PERGUNTAS-FREQUENTES.md).
