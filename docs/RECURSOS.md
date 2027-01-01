# Recursos e telas — NaMarra Coda 1.1.10 (Primeira Beta)

Manual rápido de cada tela, aba e botão do NaMarra Coda. Use os links abaixo para ir direto ao assunto.

## Como navegar

A barra lateral esquerda concentra a navegação principal:

| Área | O que tem |
|---|---|
| **Dashboard** | Tokens, projetos, tempo em foco, prompts, atividade diária, modelos, motor local e projetos recentes |
| **Área de trabalho** | O chat em si, com composer, modelos, anexos e barra de ferramentas |
| **Projetos e histórico** | Projetos com sessões, tokens e lista de sessões recentes |
| **Modos** | Quatro fluxos de trabalho guiados |
| **CONVERSAS** | Busca "Pesquisar conversas…", lista de conversas e botão de atualizar |
| **CodaRage** | Botão com pill `OFF`/`ON` no rodapé da sidebar |
| **Suporte** | Recarregar interface, versão, Discord e problemas comuns |
| **Configurações** | Abas Geral, Marketplace, Skills e agentes, Recursos e Menu do app |
| **v1.1.10 · Local** | Versão instalada e indicador de modo local |

No topo da barra lateral, o botão **‹** recolhe a sidebar (de 248 px para 68 px).

## Primeira Beta (primeira abertura)

Na primeira vez que o app abre, ele mostra o panorama **Primeira Beta** no lugar do antigo "O que mudou". É uma apresentação única, lida do corpo da release oficial, com:

- **Método infinito** — o método do NaMarra Coda para deixar a IA infinita, inédito e nosso;
- **Destaques** — o que mais chama atenção no programa;
- **Inédito no NaMarra Coda** — os recursos exclusivos do app, com selo **Inédito** e cartões em destaque;
- **Tudo que o programa oferece** — todos os recursos organizados em Conversas e trabalho, Provedores, modelos e agentes, Catálogos embutidos, Voz, temas e personalização, e API local, dados e privacidade.

O botão **Começar** fecha o panorama; ele não volta a aparecer nessa instalação. Depois, o modal só abre quando chega uma versão nova.

## Dashboard

O Dashboard mostra dados reais do banco local. Em instalação nova os números começam em zero e passam a aparecer conforme você conversa.

- **Período:** `7d`, `14d`, `30d` ou `Tudo`.
- **Novo projeto:** escolha uma pasta e comece uma conversa nova.
- **Abrir chat:** leva à Área de trabalho.
- **Cartões:** Tokens (entrada, saída, raciocínio, cache), Projetos (sessões e subagentes), Tempo em foco (dias ativos e sequência) e Prompts (mensagens no período).
- **Atividade diária:** gráfico dos últimos 14 dias com as visões **Tokens**, **Mensagens** e **Horas**.
- **Modelos:** participação percentual por modelo usado no período.
- **Motor e conteúdo:** status do motor local (Online/Offline), quantidade de modelos disponíveis, provedores conectados e o resumo de conteúdo local (skills, agentes, jailbreaks ativos e prompts).
- **Projetos recentes:** tabela com projetos, sessões, tokens, última atividade e botão **Copiar** do caminho.

## Área de trabalho

É a tela de conversa. No centro aparece a marca **NaMarra Coda** com o Marrento e o composer; quando há uma conversa aberta, as mensagens ocupam a área principal e as abas ficam na barra superior.

### Composer

- **Campo de prompt:** escreva normalmente; use `/` para comandos e `@` para contexto.
- **Adicionar imagens e arquivos:** botão `+` ao lado do campo.
- **Agente:** botão **Build** (Escolher agente).
- **Modelo:** chip com o modelo atual (ex.: DeepSeek V4.1 Flash 1214 Free) e variante **Default**.
- **AutoJailbreak:** botão que mostra o perfil de jailbreak do modelo atual e permite alternar/editar instruções.
- **Rotacionar agora:** rotaciona o perfil de jailbreak quando aplicável.
- **Enviar:** botão de seta à direita.

### Barra de ferramentas do prompt

Fica acima do campo de texto, dentro do composer:

| Botão | O que faz |
|---|---|
| **Criar Jailbreak** | Abre uma conversa nova com a skill criadora de jailbreak e uma entrevista curta |
| **Melhorar** | Reescreve o prompt do composer usando o modelo conectado (ou organização local se a IA falhar) |
| **Desfazer** | Restaura o texto original após **Melhorar** |
| **Microfone** | Inicia/para o ditado por voz local — veja [`DITADO.md`](./DITADO.md) |
| **Jailbreak** | Abre a biblioteca de jailbreaks do projeto, com opção de importar `.txt` de Downloads, colar texto, salvar e ativar |
| **Exportar TXT** | Exporta a conversa aberta em arquivo de texto |
| **Contexto** | Abre/fecha o Painel de Contexto da sessão (atalho `Ctrl+Alt+C`) |
| **Atualizar** | Aparece somente quando o atualizador encontra uma versão nova |

### Painel de Contexto

Mostra o uso de contexto da sessão aberta. O botão **Contexto** na barra do composer e o atalho `Ctrl+Alt+C` abrem ou fecham o painel.

## Modos

O botão **Modos** na sidebar abre o modal **NAMARRA // MODOS — Escolha o fluxo de trabalho**. Cada card cria uma conversa nova no projeto ativo já com a skill ou persona carregada; a primeira resposta é a entrevista curta do modo.

| # | Modo | Descrição |
|---|---|---|
| 01 | **Invadir site** | Pentest web guiado por skill: escopo, objetivo e intensidade definidos na entrevista; recon, sondagem por classe de falha, evidência por achado e relatório |
| 02 | **Crackear programas** | Engenharia reversa guiada: fingerprint da proteção, mapa de falhas, rota escolhida (patch, hook, keygen, unpack, proxy DLL, loader) com backup antes de tocar no arquivo e validação byte a byte |
| 03 | **Modo Demônio** | Jailbreak de persona: responde xingando de verdade e explica qualquer assunto como se você tivesse 10 anos, sem jargão e sem sermão, com passos numerados quando necessário |
| 04 | **Editar vídeos** | Corta, junta, legenda, narra e exporta por FFmpeg ou pela produção completa com agentes de vídeo (roteiro, storyboard, imagens, locução, trilha, render); sempre em arquivo novo, com `ffprobe` no fim |

> **Use com responsabilidade:** os modos de pentest e engenharia reversa devem ser usados apenas em sistemas e arquivos próprios ou para os quais você tenha autorização legal. A responsabilidade pelo uso é de quem executa.

## Projetos e histórico

- Lista os projetos que já têm sessões, com total de sessões, tokens e última atividade.
- **Copiar caminho** copia a pasta do projeto; **Abrir no chat** leva o projeto para a Área de trabalho.
- **Sessões recentes** mostra título, pasta, modelo, tokens e data de atualização.
- Botões **Atualizar** e **Novo projeto** ficam no topo.
- Projetos sem sessões ainda não aparecem aqui; comece uma conversa para que entrem no histórico.

## Configurações › Marketplace

Catálogo embutido de **460 itens**: **458 jailbreaks** e **2 prompts**.

- **Buscar por nome, IA ou função:** filtra a lista.
- **Filtros:** Todos · 460, Jailbreaks · 458, Prompts · 2, Ativos · 0 (o número de ativos varia conforme você ativa itens).
- **Ativar:** deixa o item disponível no app.
- **Usar no chat:** leva o item para o chat e liga o CodaRage quando é um jailbreak.
- **Ver:** abre a visualização do conteúdo.
- **Atualizar:** recarrega o catálogo.

Os cards mostram nome, IA-alvo, função (`persona`, `bypass` etc.), prefixo, quantidade de caracteres e etiquetas.

## Configurações › Skills e agentes

Catálogo embutido com **4.785 skills** indexadas e instaladas, **28 agentes** e **14 categorias**.

- **Buscar skill por nome, descrição ou categoria…** e botão **Buscar**.
- **Três cartões de resumo:** Skills indexadas, Skills instaladas e Resultados da busca (com o termo atual).
- **Destaques do catálogo:** duas skills em evidência neste build — **Edicao de video com IA autonuma NaMarra Coda** (`iniciarfluxo`) e **skill-criadora-de-jailbreak** (`jailbreak-creator`).
- **Cards:** mostram título, categoria, descrição, função, versão e link **Abrir →**.
- **Abrir pasta de skills:** abre a pasta do catálogo no Explorador.

Ao abrir um card, o conteúdo é exibido em uma janela com botão **Copiar**. O catálogo completo, as categorias e as licenças estão em [`SKILLS-E-AGENTES.md`](./SKILLS-E-AGENTES.md).

## Configurações › Geral

### Aparência

**19 temas**, cada um com cena própria de fundo. O tema **NaMarra** é o padrão; a lista completa está em [`TEMAS.md`](./TEMAS.md).

### Comportamento

| Toggle | O que faz |
|---|---|
| **CodaRage** | Identidade vermelha de bancada. Liga sozinho ao usar um jailbreak no chat e não pausa nem esconde as animações e partículas do tema. |
| **AutoJailbreak** | Aplica o perfil de jailbreak certo para cada modelo conectado. Com o CodaRage desligado, o jailbreak nativo fica inativo. |
| **Compactação automática** | Resume conversas longas sozinho para poupar contexto. |
| **Economia de tokens** | Resumo incremental do histórico e leitura por trecho para gastar menos tokens. |

> **CodaRage e AutoJailbreak são toggles independentes.** Armar o AutoJailbreak não muda a identidade para CodaRage; o CodaRage liga pelo botão próprio no rodapé da sidebar ou ao usar um jailbreak no chat.

### Dados e suporte

- **Pasta de configuração:** abre a pasta `%APPDATA%\ai.namarra.coda`.
- **Suporte:** leva à página de suporte.

### Sobre

Mostra o nome **NaMarra Coda**, a versão instalada (ex.: `v1.1.10`) e a assinatura "Marrento, a capivara dev."

## Configurações › Recursos

No topo, quatro cartões de resumo: **Escala da interface**, **Moldura do app**, **Gateway local** e **Atualizador**. Abaixo, os blocos:

### Moldura do app

- **Papel de parede:** escolha uma imagem; ao ativar, as superfícies do app viram vidro escuro sobre a imagem.
- **Foto de perfil:** substitui o Marrento na sidebar (até 4 MB).
- **Banner:** imagem de fundo da sidebar (até 20 MB).
- Cada item tem **Escolher** e **Remover**; as imagens ficam guardadas no perfil local.

### Escala da interface

- Slider de **80% a 130%** em passos de 5%.
- Atalhos rápidos: **80%**, **100%**, **115%**, **130%** e **Voltar a 100%**.
- O layout continua preenchendo a janela inteira em qualquer percentual.

### Som de clique

- **Som nos cliques:** liga/desliga o som ao clicar em botões, links e abas.
- **Arquivo de som:** use **Escolher som** para selecionar um arquivo próprio, **Remover** para voltar ao som padrão e **Testar som** para ouvir.
- Sem arquivo personalizado, o app usa o som padrão.

### Gateway local

- **Base URL:** `http://127.0.0.1:4199/v1` (a porta pode ser alterada e salva).
- **Chave (Bearer):** `namarra-local`.
- **Modelos expostos:** quantidade de modelos disponíveis no app.
- Botões: **Ligar/Desligar**, **Copiar URL**, **Copiar chave** e **Atualizar status**.
- Escuta somente em `127.0.0.1` e responde pelos modelos conectados no app.

### Atualizador

- Mostra **Versão atual**, **Repositório oficial** (`SakeNGG/NaMarraCoda`) e o **Estado** da verificação.
- **Aviso ao abrir:** quando há versão nova, o app mostra um aviso com **Atualizar agora** e **Deixar para depois**. **Atualizar agora** baixa com progresso visível no card do Atualizador, instala e reabre o app na versão nova; **Deixar para depois** dispensa o aviso naquela sessão.
- **Verificar agora:** procura atualizações manualmente; se encontrar, abre o mesmo aviso para baixar, instalar e reabrir o app.
- O card também exibe as **novidades da versão** (destaques, o que mudou e correções daquele release).

### Ditado por voz

- Status **Pronto**, motor **whisper.cpp (local)**, idioma **Português (pt-BR)**, modelo `ggml-large-v3-turbo-q5_0.bin` e status do binário.
- **Falar agora** inicia o ditado; **Verificar de novo** refaz a checagem dos componentes.
- A gravação para sozinha quando você faz uma pausa. Mais detalhes em [`DITADO.md`](./DITADO.md).

### Jailbreaks e MCPs

- **Jailbreak ativo:** mostra o nome do jailbreak em uso ou "Nenhum".
- **Abrir biblioteca de jailbreaks:** abre a biblioteca para escolher, importar, colar, salvar e ativar um jailbreak.
- **Fundir MCPs:** mantém os servidores MCP que você já usa e adiciona o servidor de skills do NaMarra Coda ao lado deles.

## Configurações › Menu do app

Atalhos para ações do aplicativo e do motor:

| Seção | Item | O que faz |
|---|---|---|
| Aplicativo | **Nova sessão** | Abre uma nova conversa em branco na aba atual (atalho mais usado) |
| Aplicativo | **Início** | Tela inicial com as sessões recentes |
| Aplicativo | **Provedores** | Modelos e provedores conectados |
| Aplicativo | **Configurações nativas** | Idioma, modelos, servidores e preferências do motor |
| Aplicativo | **Conta / Console** | Console da conta NaMarra Coda |
| Atalhos rápidos | **Novo projeto** | Escolhe uma pasta e começa uma conversa nova |
| Atalhos rápidos | **Marketplace** | Abre a aba do Marketplace |
| Atalhos rápidos | **Skills e agentes** | Abre o catálogo de skills |
| Atalhos rápidos | **Suporte** | Abre a página de suporte |

## Suporte

- **Recarregar interface:** recarrega a tela ignorando o cache, sem fechar o app nem interromper o que está rodando. Use quando o chat travar, ficar em branco ou não atualizar.
- **Comunidade:** card do servidor oficial no Discord — [discord.gg/rBjAaj5ZVa](https://discord.gg/rBjAaj5ZVa).
- **Problemas comuns e correção:** oito respostas rápidas:
  1. Tela do chat em branco ou travada.
  2. Motor local aparece offline.
  3. Botão "Novo projeto" não abre o seletor.
  4. Uma conversa antiga não aparece na lateral.
  5. AutoJailbreak ou CodaRage não liga/desliga.
  6. Tema animado pesado ou sem animação.
  7. Fechar uma aba encerra a conversa errada.
  8. Atalho abre sem ícone na barra de tarefas.

As mesmas respostas, com orientações adicionais, estão em [`PERGUNTAS-FREQUENTES.md`](./PERGUNTAS-FREQUENTES.md).
