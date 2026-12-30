# Privacidade e dados locais — NaMarra Coda

Resumo direto do que o app guarda, onde guarda e o que pode sair da sua máquina.

## O que fica local

O perfil do NaMarra Coda fica em `%APPDATA%\ai.namarra.coda`. Nele podem existir:

- **preferências de interface** — tema, CodaRage, AutoJailbreak, compactação automática, economia de tokens, escala, som de clique, moldura e layout da sidebar;
- **conversas, mensagens, projetos e sessões** salvas no banco local;
- **prompts, jailbreaks ativados e configuração do motor**;
- **catálogo de skills e agentes** — lido dos arquivos embutidos no aplicativo e indexado localmente;
- **imagens de moldura** — papel de parede, foto de perfil e banner copiados para o perfil local;
- **logs locais** em `%APPDATA%\ai.namarra.coda\logs`.

O **Dashboard** é alimentado por esses dados locais. O NaMarra Coda não envia telemetria de uso para servidores do NaMarra.

## O que pode sair da sua máquina

O app só se comunica com serviços externos nestas situações:

| Situação | O que acontece |
|---|---|
| **Conversar com um modelo** | O texto enviado, os anexos e os dados da requisição seguem para o provedor de IA que você configurou, sujeitos à política de privacidade desse provedor. |
| **Listar modelos, melhorar prompt ou usar recursos de IA** | A solicitação vai para o provedor conectado. O botão **Melhorar** usa o modelo conectado e pode cair para organização local se a IA falhar. |
| **Verificar atualizações** | O atualizador consulta o repositório oficial no GitHub. Se você instalar uma atualização, o download vem desse repositório. |
| **Abrir o Discord** | O convite `discord.gg/rBjAaj5ZVa` só é aberto quando você clica no card da comunidade ou no link. |
| **Abrir links externos** | O navegador padrão abre o endereço escolhido por você. |

### Credenciais de API

Chaves e credenciais ficam apenas no perfil local do app, em `%APPDATA%\ai.namarra.coda\xdg\state\opencode` e/ou na configuração do provedor. Elas não são embutidas no instalador nem enviadas ao NaMarra.

### Gateway local

Quando ligado em **Configurações › Recursos › Gateway local**, o app abre uma API compatível com OpenAI em `127.0.0.1` (porta padrão `4199`, chave padrão `archive-local`). Ele:

- escuta **somente na máquina local** (`127.0.0.1`), não na rede;
- responde usando os modelos conectados no app;
- pode ser acessado por qualquer programa ou usuário da mesma máquina que tenha a URL e a chave enquanto estiver ligado.

Desligue o gateway quando não estiver usando e troque a porta se ela conflitar com outro programa.

### Ditado por voz

O áudio do ditado é processado **localmente** pelo `whisper.cpp`; ele não é enviado ao NaMarra nem ao seu provedor de IA. O texto só segue para o provedor se você enviar a mensagem ou usar **Melhorar** no prompt.

## Saiba antes de compartilhar

- O instalador não contém suas credenciais nem seus dados.
- Capturas de tela podem mostrar caminhos como `C:\Users\<seu-usuário>`, nomes de projetos e títulos de conversas. Evite compartilhar prints com informações sensíveis.
- Logs podem conter caminhos, IDs de sessão e trechos de requisição. Revise antes de anexar em um relato.
- Ao doar, vender ou passar o computador adiante, remova `%APPDATA%\ai.namarra.coda`.

## Limpar os dados

1. Feche o NaMarra Coda.
2. Exclua `%APPDATA%\ai.namarra.coda` — isso remove conversas, preferências, configurações, prompts, imagens de moldura e logs.
3. Reabra o app para recriar o perfil limpo.

Para remover o aplicativo por completo, siga também os passos de desinstalação em [`INSTALACAO.md`](./INSTALACAO.md).

## Menores de idade

O NaMarra Coda não é direcionado a menores de idade.

## Dúvidas

Fale com a comunidade em [discord.gg/rBjAaj5ZVa](https://discord.gg/rBjAaj5ZVa). Ao pedir ajuda, nunca envie chaves de API, tokens de acesso ou arquivos de configuração com credenciais.
