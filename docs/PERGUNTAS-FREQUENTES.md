# Perguntas frequentes — NaMarra Coda

Respostas rápidas para as dúvidas mais comuns de quem está começando ou resolveu um problema no dia a dia.

## Instalação e download

### Qual é o arquivo certo para baixar?

Na página de **[Releases](https://github.com/SakeNGG/NaMarraCoda/releases/latest)**, baixe **`NaMarraCoda-Setup.exe`** (1.235.993.600 bytes, ≈ 1,15 GB · 1178,74 MB) e, se quiser conferir, o `SHA256SUMS.txt`.

### Como sei se o download está completo?

Compare o SHA-256 com o hash oficial:

```text
0D0416BCB82E57759AEB01C937B7E9402510F2838FA8C39F945412BC9E4727E9
```

No PowerShell:

```powershell
Get-FileHash .\NaMarraCoda-Setup.exe -Algorithm SHA256 | Format-List
```

Se o hash ou o tamanho não baterem, apague o arquivo e baixe de novo.

### O Windows mostrou um aviso do SmartScreen. É seguro?

O instalador não é assinado com certificado comercial. Depois de conferir o hash, clique em **Mais informações → Executar assim mesmo**.

### Existe instalação sem interface?

Sim. Execute:

```powershell
Start-Process .\NaMarraCoda-Setup.exe -ArgumentList "/silent" -Wait
```

### Onde o app é instalado?

Em `%LOCALAPPDATA%\Programs\NaMarraCoda`. Os atalhos **NaMarra Coda** ficam na Área de Trabalho e no Menu Iniciar, e **NaMarra Coda CLI** no Menu Iniciar. Seus dados ficam em `%APPDATA%\ai.namarra.coda`.

### O app não abre. O que fazer?

Feche uma possível instância antiga travada pelo Gerenciador de Tarefas e abra novamente. Se o problema persistir, reinstale com o instalador oficial e verifique os logs em `%APPDATA%\ai.namarra.coda\logs`.

## Primeiros passos e modelos

### O NaMarra Coda tem um método para deixar a IA infinita?

Sim. O método do NaMarra Coda para deixar a IA infinita é **inédito** e **nosso** — nasceu aqui no projeto e não é cópia de nada que já existia.

### O app já vem com créditos de IA?

Não. O NaMarra Coda é o aplicativo; você conecta os provedores e modelos que quer usar. O uso depende das contas/chaves configuradas por você.

### Onde conecto meu provedor/modelo?

Abra **Configurações › Menu do app › Provedores** (ou **Configurações nativas**) e configure o provedor. Depois, escolha o modelo no chip do composer, na **Área de trabalho**.

### O modelo não responde. O que verificar?

1. Confira se o provedor/modelo está configurado corretamente em **Configurações › Menu do app › Provedores**.
2. Teste a conexão de rede e, se usar chave de API, confira se ela é válida e tem saldo/cota.
3. Veja se o modelo aparece na lista de modelos disponíveis no Dashboard (**Motor e conteúdo**).
4. Se o chat ficar em branco ou travado, use **Suporte › Recarregar interface**.

### O Dashboard está zerado. É normal?

Sim, em instalação nova. Os números vêm do uso real: depois das primeiras conversas e respostas, tokens, projetos, prompts e atividade diária aparecem. Se você já conversou e os números continuarem zerados, abra **Dashboard** e clique em **Atualizar**.

## Conversas, projetos e abas

### Uma conversa antiga não aparece na lateral

Clique no botão de **atualizar** no topo da seção **CONVERSAS** (barra esquerda). Se ainda faltar, abra **Projetos e histórico** para ver todas as sessões salvas por projeto.

### Como excluir uma conversa?

Na lista lateral de **CONVERSAS**, use o ícone de lixeira da conversa e confirme. A sessão é removida do banco local e a aba correspondente é fechada.

### Como começar um projeto novo?

Use **Novo projeto** no Dashboard ou em **Projetos e histórico**, ou **Configurações › Menu do app › Novo projeto**. Escolha a pasta e comece a conversa. Se a janela estiver minimizada ou atrás de outra, o app a traz para frente antes de abrir o seletor.

### Fechei a aba errada. E agora?

Feche sempre pelo "×" da própria aba na barra superior. A última aba restante volta para a tela inicial em vez de encerrar o app. Para abrir outra conversa, use **Configurações › Menu do app › Nova sessão**.

### O histórico mostra "Nenhum projeto com sessões ainda"

Isso aparece quando você abre **Projetos e histórico** antes de ter sessões registradas. Converse na **Área de trabalho** e clique em **Atualizar**; o projeto e as sessões passam a aparecer com tokens reais.

## Modos, Marketplace e Skills

### O que acontece ao clicar em um dos Modos?

Cada modo (**Invadir site**, **Crackear programas**, **Modo Demônio** ou **Editar vídeos**) abre uma conversa nova no projeto ativo, já com a skill ou persona carregada. A primeira resposta é uma entrevista curta para definir o trabalho. Cada modo fica na própria sessão.

### Posso usar os modos de pentest e engenharia reversa em qualquer alvo?

Não. Use apenas em sistemas e arquivos próprios ou para os quais você tenha autorização legal. A responsabilidade pelo uso é de quem executa.

### Qual a diferença entre "Ativar" e "Usar no chat" no Marketplace?

- **Ativar** deixa o item disponível no app.
- **Usar no chat** leva o item para a conversa e, quando é um jailbreak, liga o CodaRage.
- **Ver** mostra o conteúdo sem aplicar.

### Por que o Marketplace tem 460 itens e nem todos são prompts?

São **458 jailbreaks** e **2 prompts**. Use os filtros **Jailbreaks** e **Prompts** para separar cada tipo.

### Quantas skills existem?

**4.785 skills** indexadas e instaladas, em **14 categorias**, além de **28 agentes** no catálogo. Abra **Configurações › Skills e agentes** para buscar, ler e copiar.

### Como faço para ver uma skill inteira?

Clique no card ou em **Abrir →**. A janela mostra o conteúdo e oferece o botão **Copiar**. Arquivos individuais também podem ser acessados em **Abrir pasta de skills**.

## Aparência, CodaRage e desempenho

### Meu tema mudou. Como volto ao padrão?

Abra **Configurações › Geral › Aparência** e selecione **NaMarra**.

### AutoJailbreak e CodaRage não ligam/desligam juntos

Eles são **toggles independentes** em **Configurações › Geral › Comportamento**. Armar o AutoJailbreak não muda a identidade para CodaRage. O CodaRage liga pelo botão próprio no rodapé da sidebar ou ao usar um jailbreak no chat.

### O tema animado está pesado ou sem animação

**Neve**, **Sakura**, **Oceano Vivo** e **Fogo** continuam animados com o CodaRage ligado; as partículas só pausam quando a janela fica oculta. Trocar de tema em **Configurações › Geral › Aparência** reinicia a cena. Se necessário, use um tema sem animação.

### O atalho está sem ícone na barra de tarefas

O app reaplica o ícone ao abrir a janela. Se o ícone antigo ficar em cache, fixe e desfixe o atalho da barra de tarefas.

## Ditado por voz

### Como dito um texto?

Clique no **microfone** na barra do composer ou em **Configurações › Recursos › Ditado por voz › Falar agora**, fale e faça uma pausa. A gravação para sozinha e o texto entra no composer. O guia completo está em [`DITADO.md`](./DITADO.md).

### O ditado funciona offline?

Sim. A transcrição usa `whisper.cpp` local e o modelo já incluído no instalador. A internet só é usada se você pedir para **Melhorar** o texto com o modelo conectado.

### O ditado mostra "Configurar"

Isso indica que o motor ou o modelo local não foi encontrado. Reinstale o NaMarra Coda com o instalador oficial 1.1.10 (Primeira Beta) ou mais recente e clique em **Verificar de novo** em **Configurações › Recursos › Ditado por voz**.

## Gateway local

### Para que serve o Gateway local?

Para usar os modelos conectados no NaMarra Coda em qualquer cliente compatível com OpenAI (por exemplo, outro app de chat ou uma ferramenta de automação).

### Quais são a URL e a chave?

Com a porta padrão: **Base URL** `http://127.0.0.1:4199/v1` e **chave** `namarra-local`. Ligue o gateway em **Configurações › Recursos › Gateway local**; os botões **Copiar URL** e **Copiar chave** copiam os valores atuais.

### O gateway é acessível por outros computadores?

Não. Ele escuta somente em `127.0.0.1` (a própria máquina). Desligue-o quando não estiver em uso.

### Posso mudar a porta?

Sim. Em **Recursos › Gateway local**, informe a nova porta (entre 1024 e 65535), clique em **Salvar porta** e ligue o gateway novamente.

## Atualização, desinstalação e suporte

### Como atualizo o app?

Ao abrir, o app verifica sozinho se há versão nova e mostra um aviso com **Atualizar agora** ou **Deixar para depois**. **Atualizar agora** baixa com o progresso visível no card do Atualizador, instala e reabre o app na versão nova. **Deixar para depois** dispensa o aviso naquela sessão; na próxima abertura o app verifica de novo. Para procurar na hora, abra **Configurações › Recursos › Atualizador** e clique em **Verificar agora**. O card do Atualizador também exibe as **novidades da versão**. Também é possível baixar o instalador da versão mais recente em [Releases](https://github.com/SakeNGG/NaMarraCoda/releases) e instalar por cima.

### O que aparece na primeira vez que abro o app?

O panorama **Primeira Beta**, com os destaques da versão, o que é inédito no NaMarra Coda e tudo o que o programa oferece, organizado por área. Ele aparece só na primeira abertura; depois, o modal "O que mudou" só volta quando houver uma versão nova.

### Apareceu "maximum context length" ou "Response still truncated"

São dois limites do provedor de IA: o de **contexto** (a conversa ficou grande demais para o modelo) e o de **saída** (a resposta passou do máximo de tokens e o app tentou continuar duas vezes). A **Compactação automática** já vem ligada por padrão e resume os turnos antigos antes do limite — verifique o chip **Compactação automática ligada** na página inicial. Se o erro aparecer mesmo assim, abra uma conversa nova para começar com contexto limpo.

### Como desinstalo?

Feche o app, exclua `%LOCALAPPDATA%\Programs\NaMarraCoda` e os atalhos. Para apagar também conversas, preferências e logs, exclua `%APPDATA%\ai.namarra.coda`. Não há desinstalador separado.

### Tela do chat em branco ou travada

Abra **Suporte** e clique em **Recarregar interface**. O app recarrega sem fechar e volta para a última tela. Se precisar, depois abra **Configurações › Menu do app › Início**.

### "Motor local aparece offline"

O app tenta reconectar sozinho ao serviço. Se a conversa não carregar, use **Suporte › Recarregar interface**; a conexão é refeita sem fechar o app.

### Onde falo com outras pessoas ou reporto um problema?

Entre no servidor oficial do Discord: **[discord.gg/rBjAaj5ZVa](https://discord.gg/rBjAaj5ZVa)**. Ao relatar um problema, informe a versão exibida no rodapé da sidebar, o passo a passo e a mensagem de erro. Nunca compartilhe chaves de API nem dados pessoais.

## Privacidade e dados

### Onde ficam minhas conversas e preferências?

Em `%APPDATA%\ai.namarra.coda`. O botão **Configurações › Geral › Pasta de configuração** abre essa pasta.

### O NaMarra Coda envia meus dados para o NaMarra?

O app não envia telemetria de uso para servidores do NaMarra. Quando você conversa, o texto segue para o provedor de IA que você configurou. O atualizador consulta o repositório oficial no GitHub. Veja todos os detalhes em [`PRIVACIDADE.md`](./PRIVACIDADE.md).

### Como apago tudo e começo do zero?

Feche o app, exclua `%APPDATA%\ai.namarra.coda` e abra novamente. O app recria um perfil limpo.
