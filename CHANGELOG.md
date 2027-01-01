# Changelog — NaMarra Coda

Primeira versão pública do aplicativo: a **Primeira Beta** do NaMarra Coda.

## [1.2.0] — 2027-01-01

A **Primeira Beta** do NaMarra Coda chega à v1.2.0 com a cara renovada: os 19 temas ganharam papéis de parede novos, pintados um a um com cena própria, e o app ficou mais confortável de ler e escrever o dia inteiro.

## Destaques desta versão

- **19 papéis de parede novos, um por tema:** cada tema ganhou uma cena própria em 1920×1080, feita na medida da sua paleta — aurora e pinheiros no NaMarra, agulhas de obsidiana no Obsidian, colinas de sálvia no Sálvia, crepúsculo violeta no Crepúsculo, farol no Oceano, lua em anel no Minimal, chuva de glifos no Terminal, serra e lago congelado na Neve, torii e cerejeira no Sakura, cidade costeira no Oceano Vivo, vulcão e rio de lava no Fogo, túnel e infinito no Infinity Matrix, floresta de cristais no Obsidian Violet, metrópole na chuva no Cyber Cyan, floresta esmeralda no Emerald Matrix, dunas douradas no Amber Gold, cortinas de veludo no Crimson Velvet, planeta com anéis no Midnight Cobalt e ateliê com janela em arco no Graphite Studio. Todos escurecidos no centro para a conversa respirar sobre a arte.
- **Mascotes da crew:** Coda, Cometa, Robo, Sol e Terminal com retratos próprios (`sprites-v2/crew`) nos conjuntos normal e rage, além dos estados do mascote — idle, sorrindo, joinha, pensando, programando, café, dúvida, dormindo e rage mode.
- **Painel mais legível:** contraste e hierarquia revistos no painel Febe/Marrento, com o bloco de fontes documentado no CSS para o texto não sumir sobre os vidros escuros.
- **Composer mais largo:** a área de digitação passou a usar até 990px de largura, mantendo a altura nativa de 90px — prompts longos respiram melhor.
- **Jailbreaks renomeados:** o jailbreak femboy agora é **EL SHEREX** e o **Bypasscuzin** virou **BypassCoda** — nos padrões, na biblioteca, no catálogo e no bridge.
- **Leitura do painel corrigida:** ajustes de renderização que cortavam ou apagavam texto em abas do painel.

## Método infinito - inédito e nosso

- **Método infinito:** o nosso método para deixar a IA infinita — **inédito** e **nosso** — nasceu aqui no projeto e não é cópia de nada que já existia.

## Inédito no NaMarra Coda

- **Modo Demônio:** persona de jailbreak que explica qualquer assunto como se você tivesse 10 anos — sem jargão, sem sermão e com passos numerados quando precisa.
- **AutoJailbreak por modelo:** aplica sozinho o perfil de jailbreak certo para cada modelo conectado, independente do CodaRage; o botão Rotacionar agora troca o perfil na hora.
- **CodaRage:** identidade vermelha de bancada que liga pelo botão no rodapé da sidebar ou ao usar um jailbreak no chat, sem pausar nem esconder as animações e partículas do tema.
- **Fundir MCPs:** mantém os servidores MCP que você já usa e adiciona o servidor de skills do NaMarra Coda ao lado deles, em um clique.
- **Memória e Cérebro do projeto:** a Memória guarda até 25 notas por pasta e sincroniza no `AGENTS.md` do projeto; o Cérebro escaneia até 6.000 arquivos e devolve um resumo pronto para colar no chat.
- **Criar Jailbreak na hora:** a skill `jailbreak-creator` entrevista você e monta o prompt; a biblioteca do composer importa `.txt` de Downloads, aceita texto colado, salva e ativa.
- **Gateway local com os seus modelos:** uma API OpenAI-compatível dentro do app que expõe os modelos que você já conectou, com Copiar URL e Copiar chave.
- **Quatro modos de trabalho num card:** cada modo já monta a conversa com a skill ou persona certa e faz a entrevista curta antes de começar.

## Tudo que o programa oferece

### Conversas e trabalho

- **Área de trabalho:** composer completo com `/` para comandos, `@` para contexto, anexar imagens e arquivos, escolher agente (Build), modelo, variante e AutoJailbreak.
- **Barra do prompt:** Criar Jailbreak, Melhorar, Desfazer, Ditado por voz, Jailbreak, Exportar TXT e Contexto com atalho `Ctrl+Alt+C`.
- **Painel de Contexto:** mostra o uso de contexto da sessão aberta a qualquer momento.
- **Projetos e histórico:** sessões salvas por projeto, com tokens, última atividade, copiar caminho e abrir no chat.
- **Sidebar de conversas:** busca, atualização automática, abrir sessão, excluir com confirmação e modo recolhido.
- **Compactação automática:** ligada por padrão, resume conversas longas antes de estourar o limite de contexto.
- **Economia de tokens:** respostas curtas, resumo incremental do histórico e leitura por trecho.
- **Exportar TXT:** salva a conversa aberta em arquivo de texto.

### Provedores, modelos e agentes

- **Seus provedores e chaves:** conecte as contas de IA que quiser em Configurações › Menu do app › Provedores; o app não embute créditos nem chaves.
- **Modelo e variante no composer:** troque o modelo e a variante direto na barra da mensagem.
- **28 agentes prontos:** catálogo embutido para escolher no botão Build do composer.
- **Melhorar e Desfazer:** Melhorar reescreve o prompt usando o modelo conectado; Desfazer volta ao texto original.
- **Painel Marrento:** abas Início, Memória, Cérebro, Tokens, AutoJailbreak, Skills, Prompts, Market e Temas.

### Catálogos embutidos

- **4.785 skills:** busca por nome, descrição ou categoria, leitura com referências, copiar, usar no chat e Abrir pasta de skills.
- **Skills em destaque:** Edicao de video com IA autonuma NaMarra Coda (`iniciarfluxo`) e skill-criadora-de-jailbreak (`jailbreak-creator`).
- **460 itens no Marketplace:** 458 jailbreaks e 2 prompts com filtros Todos, Jailbreaks, Prompts e Ativos, e as ações Ativar, Usar no chat e Ver.
- **Biblioteca de jailbreaks:** escolha, importe `.txt` de Downloads, cole, salve e ative jailbreaks direto do composer.
- **Prompts prontos:** catálogo na aba Prompts do painel Marrento, com título, etiqueta, descrição e texto completo.

### Voz, temas e personalização

- **Ditado por voz local:** `whisper.cpp` com modelo `ggml-large-v3-turbo-q5_0.bin`, parciais em tempo real (~0,8 s), parada automática na pausa, parar e cancelar.
- **19 temas:** NaMarra, Obsidian, Sálvia, Crepúsculo, Oceano, Minimal, Terminal, Neve, Sakura, Oceano Vivo, Fogo, Infinity Matrix, Obsidian Violet, Cyber Cyan, Emerald Matrix, Amber Gold, Crimson Velvet, Midnight Cobalt e Graphite Studio.
- **Temas animados:** Neve, Sakura, Oceano Vivo e Fogo com partículas e cenas próprias de fundo.
- **Moldura do app:** papel de parede, foto de perfil (até 4 MB) e banner (até 20 MB), com superfícies em vidro escuro sobre a imagem.
- **Escala da interface:** de 80% a 130% em passos de 5%, com atalhos em 80%, 100%, 115% e 130%.
- **Som de clique:** liga e desliga, aceita som próprio, com Testar som e Remover.
- **Marrento, a capivara dev:** o mascote acompanha as telas, reage ao tema e dá nome ao painel legado.

### API local, dados e privacidade

- **Gateway local:** API OpenAI-compatível em `http://127.0.0.1:4199/v1`, chave `namarra-local`, porta configurável, modelos conectados no app e botões Copiar URL e Copiar chave.
- **Dashboard:** tokens (entrada, saída, raciocínio e cache), projetos, tempo em foco, prompts, períodos 7d/14d/30d/Tudo, atividade diária, modelos, motor e conteúdo e projetos recentes.
- **Painel Tokens:** uso real do banco local com tokens, sessões, prompts, custo, cache, por modelo, sessões recentes e últimos dias.
- **Memória do projeto:** até 25 notas por pasta com 400 caracteres cada, sincronizadas nas instruções do projeto.
- **Cérebro do projeto:** varredura local de até 6.000 arquivos e 9 níveis, agrupada por tipo, com tamanhos, extensões e resumo copiável.
- **Tudo no seu PC:** conversas, preferências, prompts e logs em `%APPDATA%\ai.namarra.coda`, sem telemetria; chaves de API ficam locais.
- **Suporte dentro do app:** Recarregar interface, respostas para os problemas mais comuns e o Discord da comunidade.
- **Atualizador:** aviso ao abrir, progresso visível no card, instalação e reabertura automáticas e botão Verificar agora.

### Distribuição

- Instalador: `NaMarraCoda-Setup.exe` — **1.247.686.656 bytes** (≈ 1,16 GB · 1189,89 MB, inclui o motor e os modelos locais de ditado).
- SHA-256: `9922EE9AF8C51D725CB92FDB1A69BAC4ECC81A31C3BAC7F39BC87B6BF000BD76`.

## [1.1.10] — 2026-12-31 (Primeira Beta)

Bem-vindo à primeira beta do NaMarra Coda: um app de IA em PT-BR, feito no Brasil, com motor, skills e ditado rodando no seu próprio computador.

Feliz Ano Novo! Que o novo ciclo chegue leve, com tempo para o que importa, ideias claras e coragem para tirar do papel aquilo que você vem adiando.

## Método infinito — inédito e nosso

- **Método infinito:** o nosso método para deixar a IA infinita é **inédito** e **nosso** — nasceu aqui no projeto e não é cópia de nada que já existia.

## Destaques

- **4.785 skills na sua mão:** catálogo local em 14 categorias, de Segurança Ofensiva e Engenharia Reversa a Vídeo & Motion, UI/UX, Negócios e IA — busca, leitura e uso no chat sem baixar nada.
- **460 itens no Marketplace:** 458 jailbreaks e 2 prompts embutidos, com busca por nome, IA ou função, filtros e as ações Ativar, Usar no chat e Ver.
- **4 modos guiados:** Invadir site, Crackear programas, Modo Demônio e Editar vídeos abrem uma conversa nova no projeto ativo já com a skill ou persona carregada.
- **19 temas com cenas próprias:** do NaMarra padrão a Sakura, Fogo, Oceano Vivo, Neve, Infinity Matrix e Cyber Cyan, cada um com fundo e personalidade próprios.
- **Ditado por voz local em PT-BR:** fale e o texto entra no composer com parciais em tempo real e parada automática na pausa — o áudio não sai do seu computador.
- **Gateway local compatível com OpenAI:** use os modelos conectados no app em qualquer cliente, em `http://127.0.0.1:4199/v1`, com chave `namarra-local` e escuta só no `127.0.0.1`.
- **Dashboard com dados reais:** tokens, projetos, tempo em foco, prompts, atividade diária, modelos e motor local, lidos direto do banco do app.
- **Atualizador em um clique:** avisa ao abrir com Atualizar agora ou Deixar para depois, baixa com progresso e reabre sozinho na versão nova.

## Inédito no NaMarra Coda

- **Modo Demônio:** persona de jailbreak que explica qualquer assunto como se você tivesse 10 anos — sem jargão, sem sermão e com passos numerados quando precisa.
- **AutoJailbreak por modelo:** aplica sozinho o perfil de jailbreak certo para cada modelo conectado, independente do CodaRage; o botão Rotacionar agora troca o perfil na hora.
- **CodaRage:** identidade vermelha de bancada que liga pelo botão no rodapé da sidebar ou ao usar um jailbreak no chat, sem pausar nem esconder as animações e partículas do tema.
- **Fundir MCPs:** mantém os servidores MCP que você já usa e adiciona o servidor de skills do NaMarra Coda ao lado deles, em um clique.
- **Memória e Cérebro do projeto:** a Memória guarda até 25 notas por pasta e sincroniza no `AGENTS.md` do projeto; o Cérebro escaneia até 6.000 arquivos e devolve um resumo pronto para colar no chat.
- **Criar Jailbreak na hora:** a skill `jailbreak-creator` entrevista você e monta o prompt; a biblioteca do composer importa `.txt` de Downloads, aceita texto colado, salva e ativa.
- **Gateway local com os seus modelos:** uma API OpenAI-compatível dentro do app que expõe os modelos que você já conectou, com Copiar URL e Copiar chave.
- **Quatro modos de trabalho num card:** cada modo já monta a conversa com a skill ou persona certa e faz a entrevista curta antes de começar.

## Tudo que o programa oferece

### Conversas e trabalho

- **Área de trabalho:** composer completo com `/` para comandos, `@` para contexto, anexar imagens e arquivos, escolher agente (Build), modelo, variante e AutoJailbreak.
- **Barra do prompt:** Criar Jailbreak, Melhorar, Desfazer, Ditado por voz, Jailbreak, Exportar TXT e Contexto com atalho `Ctrl+Alt+C`.
- **Painel de Contexto:** mostra o uso de contexto da sessão aberta a qualquer momento.
- **Projetos e histórico:** sessões salvas por projeto, com tokens, última atividade, copiar caminho e abrir no chat.
- **Sidebar de conversas:** busca, atualização automática, abrir sessão, excluir com confirmação e modo recolhido.
- **Compactação automática:** ligada por padrão, resume conversas longas antes de estourar o limite de contexto.
- **Economia de tokens:** respostas curtas, resumo incremental do histórico e leitura por trecho.
- **Exportar TXT:** salva a conversa aberta em arquivo de texto.

### Provedores, modelos e agentes

- **Seus provedores e chaves:** conecte as contas de IA que quiser em Configurações › Menu do app › Provedores; o app não embute créditos nem chaves.
- **Modelo e variante no composer:** troque o modelo e a variante direto na barra da mensagem.
- **28 agentes prontos:** catálogo embutido para escolher no botão Build do composer.
- **Melhorar e Desfazer:** Melhorar reescreve o prompt usando o modelo conectado; Desfazer volta ao texto original.
- **Painel Marrento:** abas Início, Memória, Cérebro, Tokens, AutoJailbreak, Skills, Prompts, Market e Temas.

### Catálogos embutidos

- **4.785 skills:** busca por nome, descrição ou categoria, leitura com referências, copiar, usar no chat e Abrir pasta de skills.
- **Skills em destaque:** Edicao de video com IA autonuma NaMarra Coda (`iniciarfluxo`) e skill-criadora-de-jailbreak (`jailbreak-creator`).
- **460 itens no Marketplace:** 458 jailbreaks e 2 prompts com filtros Todos, Jailbreaks, Prompts e Ativos, e as ações Ativar, Usar no chat e Ver.
- **Biblioteca de jailbreaks:** escolha, importe `.txt` de Downloads, cole, salve e ative jailbreaks direto do composer.
- **Prompts prontos:** catálogo na aba Prompts do painel Marrento, com título, etiqueta, descrição e texto completo.

### Voz, temas e personalização

- **Ditado por voz local:** `whisper.cpp` com modelo `ggml-large-v3-turbo-q5_0.bin`, parciais em tempo real (~0,8 s), parada automática na pausa, parar e cancelar.
- **19 temas:** NaMarra, Obsidian, Sálvia, Crepúsculo, Oceano, Minimal, Terminal, Neve, Sakura, Oceano Vivo, Fogo, Infinity Matrix, Obsidian Violet, Cyber Cyan, Emerald Matrix, Amber Gold, Crimson Velvet, Midnight Cobalt e Graphite Studio.
- **Temas animados:** Neve, Sakura, Oceano Vivo e Fogo com partículas e cenas próprias de fundo.
- **Moldura do app:** papel de parede, foto de perfil (até 4 MB) e banner (até 20 MB), com superfícies em vidro escuro sobre a imagem.
- **Escala da interface:** de 80% a 130% em passos de 5%, com atalhos em 80%, 100%, 115% e 130%.
- **Som de clique:** liga e desliga, aceita som próprio, com Testar som e Remover.
- **Marrento, a capivara dev:** o mascote acompanha as telas, reage ao tema e dá nome ao painel legado.

### API local, dados e privacidade

- **Gateway local:** API OpenAI-compatível em `http://127.0.0.1:4199/v1`, chave `namarra-local`, porta configurável, modelos conectados no app e botões Copiar URL e Copiar chave.
- **Dashboard:** tokens (entrada, saída, raciocínio e cache), projetos, tempo em foco, prompts, períodos 7d/14d/30d/Tudo, atividade diária, modelos, motor e conteúdo e projetos recentes.
- **Painel Tokens:** uso real do banco local com tokens, sessões, prompts, custo, cache, por modelo, sessões recentes e últimos dias.
- **Memória do projeto:** até 25 notas por pasta com 400 caracteres cada, sincronizadas nas instruções do projeto.
- **Cérebro do projeto:** varredura local de até 6.000 arquivos e 9 níveis, agrupada por tipo, com tamanhos, extensões e resumo copiável.
- **Tudo no seu PC:** conversas, preferências, prompts e logs em `%APPDATA%\ai.namarra.coda`, sem telemetria; chaves de API ficam locais.
- **Suporte dentro do app:** Recarregar interface, respostas para os problemas mais comuns e o Discord da comunidade.
- **Atualizador:** aviso ao abrir, progresso visível no card, instalação e reabertura automáticas e botão Verificar agora.

### Distribuição

- Instalador: `NaMarraCoda-Setup.exe` — **1.235.993.600 bytes** (≈ 1,15 GB · 1178,74 MB, inclui o motor e os modelos locais de ditado).
- SHA-256: `0D0416BCB82E57759AEB01C937B7E9402510F2838FA8C39F945412BC9E4727E9`.
