# Instalação e primeiros passos — NaMarra Coda 1.1.10 (Primeira Beta)

Guia passo a passo para baixar, instalar, configurar, atualizar e remover o **NaMarra Coda** no Windows.

## 1. Requisitos

| Item | Mínimo | Recomendado |
|---|---|---|
| Sistema operacional | Windows 10 x64 | Windows 11 x64 |
| Memória RAM | 4 GB | 8 GB |
| Espaço em disco | 2 GB livres | 4 GB livres |
| Tela | 1280 × 720 | 1920 × 1080 |
| Rede | Apenas para os provedores de IA que você configurar, o atualizador e links externos | — |

O instalador inclui o motor e os modelos locais de ditado por voz; por isso o arquivo é maior que um instalador comum.

## 2. Baixar

1. Abra a página de **[Releases](https://github.com/SakeNGG/NaMarraCoda/releases/latest)**.
2. Baixe o arquivo **`NaMarraCoda-Setup.exe`** — **1.235.993.600 bytes** (≈ 1,15 GB · 1178,74 MB).
3. Opcionalmente, baixe também o `SHA256SUMS.txt` para conferir a integridade junto com o instalador.

## 3. Conferir a integridade (recomendado)

Abra o PowerShell na pasta onde o arquivo foi baixado e execute:

```powershell
Get-FileHash .\NaMarraCoda-Setup.exe -Algorithm SHA256 | Format-List
```

O hash precisa ser exatamente:

```text
0D0416BCB82E57759AEB01C937B7E9402510F2838FA8C39F945412BC9E4727E9
```

Se não bater, apague o arquivo e baixe novamente. Um download interrompido pode gerar um executável incompleto.

> **Aviso do Windows:** o instalador não é assinado com certificado comercial. Se o SmartScreen aparecer, clique em **Mais informações → Executar assim mesmo** depois de conferir o hash acima.

## 4. Instalar

1. Dê dois cliques em `NaMarraCoda-Setup.exe`.
2. Aguarde a extração do pacote; o progresso aparece na janela do instalador.
3. Ao concluir, o app abre e os atalhos são criados:
   - **NaMarra Coda** na Área de Trabalho;
   - **NaMarra Coda** no Menu Iniciar;
   - **NaMarra Coda CLI** no Menu Iniciar.

### Instalação silenciosa

Para instalar sem interação, por exemplo em um script:

```powershell
Start-Process .\NaMarraCoda-Setup.exe -ArgumentList "/silent" -Wait
```

## 5. Onde o app instala e guarda dados

| O quê | Caminho |
|---|---|
| Instalação | `%LOCALAPPDATA%\Programs\NaMarraCoda` |
| Executável principal | `%LOCALAPPDATA%\Programs\NaMarraCoda\NaMarraCoda.exe` |
| Atalho do CLI | `%LOCALAPPDATA%\Programs\NaMarraCoda\shortcuts\namarra.cmd` |
| Perfil, dados e preferências | `%APPDATA%\ai.namarra.coda` |
| Configuração do motor | `%APPDATA%\ai.namarra.coda\xdg\config\opencode` |
| Banco local de sessões | dentro de `%APPDATA%\ai.namarra.coda\xdg` |
| Logs | `%APPDATA%\ai.namarra.coda\logs` |

A pasta `%APPDATA%\ai.namarra.coda` é criada no primeiro uso e preservada nas atualizações. O atalho **Configurações › Geral › Pasta de configuração** abre essa pasta rapidamente.

## 6. Primeiro uso

1. Abra o **NaMarra Coda** pelo atalho criado.
2. Na primeira vez, o app abre o panorama **Primeira Beta**: destaques, o que é inédito no NaMarra Coda e tudo o que o programa oferece, organizado por área. Ele aparece só nessa primeira abertura — feche em **Começar** e siga para o app.
3. O tema padrão já vem aplicado: **NaMarra** (verde sobre preto, com o mascote Marrento).
4. Conecte seu provedor/modelo de IA em **Configurações › Menu do app › Provedores** (ou em **Configurações nativas**). O app não inclui créditos de API: o uso depende das contas/chaves que você configurar.
5. Abra a **Área de trabalho** pelo menu lateral ou pelo botão **Abrir chat** do Dashboard, escolha o modelo no chip do composer e envie seu primeiro pedido.
6. Volte ao **Dashboard** para acompanhar tokens, projetos, tempo em foco e prompts. Em uma instalação nova, os números começam em zero e aparecem depois das primeiras conversas.
7. Em **Configurações › Marketplace**, explore os 460 itens (458 jailbreaks + 2 prompts) e use **Ativar**, **Usar no chat** ou **Ver**.
8. Em **Configurações › Skills e agentes**, busque entre as **4.785 skills** instaladas, veja os **28 agentes** contabilizados no catálogo e abra os cards para ler o conteúdo.
9. Em **Configurações › Recursos**, ajuste moldura, escala, som de clique, gateway local, atualizador, ditado por voz, jailbreaks e MCPs.

## 7. Atualizar

Há dois caminhos:

- **Pelo app:** ao abrir, o app verifica sozinho se há versão nova e mostra um aviso com **Atualizar agora** ou **Deixar para depois**. **Atualizar agora** baixa com o progresso visível no card do Atualizador, instala e reabre o app na versão nova; **Deixar para depois** dispensa o aviso naquela sessão (na próxima abertura o app verifica de novo). Para procurar na hora, abra **Configurações › Recursos › Atualizador** e clique em **Verificar agora**.
- **Manual:** baixe o instalador da versão mais recente em [Releases](https://github.com/SakeNGG/NaMarraCoda/releases) e execute `NaMarraCoda-Setup.exe` sobre a instalação existente. Seus dados em `%APPDATA%\ai.namarra.coda` são mantidos.

## 8. Desinstalar

1. Feche o NaMarra Coda. Se houver processos do app em segundo plano, encerre-os pelo Gerenciador de Tarefas.
2. Exclua a pasta `%LOCALAPPDATA%\Programs\NaMarraCoda`.
3. Exclua os atalhos **NaMarra Coda** e **NaMarra Coda CLI** da Área de Trabalho e do Menu Iniciar.
4. Opcionalmente, exclua `%APPDATA%\ai.namarra.coda` para apagar preferências, conversas, configurações, prompts e logs.

> Não há desinstalador separado; os passos acima removem tudo o que o instalador cria.

## 9. Problemas comuns

| Sintoma | O que verificar |
|---|---|
| Instalador não abre | Confira se o arquivo tem os 1.235.993.600 bytes completos e se o SHA-256 bate. |
| SmartScreen bloqueia | **Mais informações → Executar assim mesmo**, após conferir o hash. |
| App não abre | Verifique se há uma instância antiga travada no Gerenciador de Tarefas e tente novamente. |
| Dashboard zerado | É normal em instalação nova: os números aparecem depois das primeiras conversas. |
| Modelo não responde | Revise o provedor/modelo em **Configurações › Menu do app › Provedores** e a conexão de rede. |
| Chat em branco ou travado | Abra **Suporte** e clique em **Recarregar interface**. |
| Tema diferente do esperado | Em **Configurações › Geral › Aparência**, selecione **NaMarra**. |
| Dúvidas sobre recursos | Veja [`RECURSOS.md`](./RECURSOS.md) e [`PERGUNTAS-FREQUENTES.md`](./PERGUNTAS-FREQUENTES.md). |

## 10. Logs, diagnóstico e ajuda

- **Suporte** dentro do app: recarregar interface, versão instalada, comunidade e problemas comuns.
- **Logs:** `%APPDATA%\ai.namarra.coda\logs`.
- **Comunidade oficial:** [discord.gg/rBjAaj5ZVa](https://discord.gg/rBjAaj5ZVa).
- Ao relatar um problema, informe a versão (canto inferior da sidebar), o passo a passo do que aconteceu, a mensagem de erro e o trecho relevante do log. **Nunca anexe chaves de API nem dados pessoais.**
