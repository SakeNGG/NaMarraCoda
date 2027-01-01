# Changelog — NaMarra Coda

Mudanças visíveis para quem usa o aplicativo desktop no Windows.

## [1.1.10] — 2026-12-31

Feliz Ano Novo! Que o novo ciclo chegue leve, com tempo para o que importa, ideias claras e coragem para tirar do papel aquilo que você vem adiando.

Obrigado por fazer parte do NaMarra Coda em mais uma virada. Que o ano que começa traga projetos que saem do papel, conquistas de verdade e muito orgulho do que você constrói.

## Destaques

- **Aviso de atualização ao abrir:** o app verifica sozinho se há uma versão nova e mostra um aviso com as opções Atualizar agora ou Deixar para depois.
- **Atualização em um clique:** Atualizar agora baixa, instala e reabre o app na versão nova, com o progresso visível no card do Atualizador.
- **Composer mais espaçoso:** os controles da barra de mensagem (agente, modelo, AutoJailbreak, editar e rotacionar) ganharam tamanho e espaçamento para não ficarem imprensados.
- **Recursos sem espaços vazios:** os cartões de Configurações › Recursos agora se ajustam ao conteúdo e são organizados sem buracos entre eles.

## Correções

- **Cartões Gateway local e Atualizador:** o vazio grande embaixo dos cartões foi eliminado; cada um ocupa apenas o espaço que precisa.
- **Barra do compositor:** botões, microfone e Enviar ficaram alinhados e legíveis em qualquer largura de janela.
- **Aviso de atualização:** depois de escolher Deixar para depois, o aviso não insiste na mesma versão durante a sessão; ao abrir o app de novo ele verifica outra vez.

### Distribuição

- Instalador: `NaMarraCoda-Setup.exe` — **1.235.993.088 bytes** (≈ 1178,73 GB, inclui o motor e os modelos locais de ditado).
- SHA-256: `39216AFD778AC973FC5123CB34967294A4E7CCD68205DE2BB677D6ABCEF29D00`.

## [1.1.9] — 2026-12-31

## Destaques

- **Atualizador com progresso:** ao clicar em Baixar e instalar, o card do Atualizador mostra a barra de download, a porcentagem, o tamanho baixado e cada etapa até a instalação.
- **Reabre sozinho:** depois de instalar a atualização, o app abre de novo automaticamente na versão nova.

## Correções

- **Baixar e instalar:** o botão agora dá retorno na hora, fica desabilitado durante o download e volta com a opção de tentar de novo se algo falhar.
- **Instalação no lugar certo:** a atualização é aplicada na mesma pasta em que o app está instalado, sem deixar cópia antiga para trás.
- **Downloads longos:** o tempo limite do download foi ampliado para conexões mais lentas.

### Distribuição

- Instalador: `NaMarraCoda-Setup.exe` — **1.235.990.016 bytes** (≈ 1178,73 GB, inclui o motor e os modelos locais de ditado).
- SHA-256: `363ACBF19B4597BDA94E58126BA6475ED64906F2394AFE273C25861D1A34F05F`.

## [1.1.8] — 2026-12-31

## Destaques

- **Prompts arrumados:** a aba Prompts do painel agora mostra cada prompt em um cartão limpo, com título, etiqueta, descrição e informações em linhas separadas. Sem texto cortado, sem colunas espremidas e sem rolagem lateral.
- **Ícones dos provedores de volta:** a lista de provedores voltou a exibir o ícone de cada serviço ao lado do nome.
- **CodaRage com espaço:** o botão do CodaRage na barra lateral ganhou respiro e ficou separado dos outros itens.

## Correções

- **Lista de prompts:** cartões reorganizados para leitura confortável em qualquer largura de painel.
- **Barra lateral:** espaçamento ajustado ao redor do CodaRage para não ficar colado aos demais botões.

### Distribuição

- Instalador: `NaMarraCoda-Setup.exe` — **1.235.986.944 bytes** (≈ 1178,73 GB, inclui o motor e os modelos locais de ditado).
- SHA-256: `327E4CAA68AACACFBECCC7073413AC0BD1474E30968886B01E2670DD6ED508FD`.

## [1.1.7] — 2026-12-31

## Destaques

- **Skills completas com referências:** ao abrir uma skill, além do conteúdo principal agora aparecem os arquivos de referência que vêm com ela (guias, etapas, exemplos e scripts). Dá para ler cada referência, voltar para a skill, copiar ou inserir direto no composer com um clique.
- **Assistente lê as referências:** o catálogo local de skills agora entrega também a lista de referências e o conteúdo delas sob demanda, então o assistente consulta o material completo da skill, não só o resumo.

## Correções

- **Leitura de referências:** o caminho é validado e travado dentro da pasta da skill, então nenhum arquivo de fora é lido por engano.

### Distribuição

- Instalador: `NaMarraCoda-Setup.exe` — **1.235.986.944 bytes** (≈ 1178,73 GB, inclui o motor e os modelos locais de ditado).
- SHA-256: `39DC25B598FE770610B9E256F3D99E7F59CB03B275A3E2033736A9308C9BC8D6`.

## [1.1.6] — 2026-12-31

## Destaques

- **Painel reformulado:** o painel NaMarra ganhou layout novo em três colunas, abas sem rolagem lateral e apenas funções úteis: Início, Memória, Cérebro, Tokens, AutoJailbreak, Skills, Prompts, Market e Temas. Os botões RAGE e CFG saíram do cabeçalho (o CodaRage continua em Temas).
- **Tokens com dados reais:** a aba Tokens agora mostra o uso verdadeiro da sua conta: tokens totais, entrada, saída, raciocínio, cache lido e escrito, sessões, prompts, custo, uso por modelo, sessões recentes e últimos dias. Também traz o estado real da Economia de tokens, o quanto da entrada veio do cache e a compactação automática.
- **Memória e Cérebro explicados:** cada aba abre com um guia curto de para que serve, como funciona e o intuito, além de um passo a passo. O Cérebro também ganhou um resumo numérico do projeto escaneado (arquivos, tamanho e grupos ativos).
- **Botão Enviar redesenhado:** novo visual em destaque com o acento do tema, estado desligado limpo e microfone na mesma altura.
- **Nova sessão mais fácil:** o botão de nova conversa foi para a barra lateral, ao lado de Conversas, e também aparece em Projetos e histórico. O botão antigo escondido atrás do menu saiu.
- **Fonte pixel no app todo:** títulos, menus, botões e abas usam a fonte pixelada do título "Projetos e histórico", com uma subfonte legível para o chat e o corpo do texto.
- **Colar no composer:** o botão Colar agora funciona direto na caixa de mensagem.

## Correções

- **Economia de tokens:** o botão não funcionava como interruptor na aba Tokens; agora liga e desliga na hora e atualiza os indicadores.
- **Colar no chat:** corrigido o colar que não preenchia o campo de mensagem em versões recentes.
- **Ajustes visuais:** abas e etiquetas sem texto cortado em janelas estreitas, e contadores de Tokens com identificadores corretos (sessões, prompts e custo deixam de se misturar com o contador manual).

### Distribuição

- Instalador: `NaMarraCoda-Setup.exe` — **1.235.983.872 bytes** (≈ 1178,73 GB, inclui o motor e os modelos locais de ditado).
- SHA-256: `237A275EECF1B791D45D5742C4FDE556760E23D628DDA88B24DB0898916384C9`.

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
