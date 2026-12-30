# Privacidade e dados locais — NaMarra Coda

Resumo do que o app guarda, onde guarda e o que sai da sua máquina.

## O que fica local

Todo o estado do NaMarra Coda fica no perfil do usuário, em `%APPDATA%\ai.namarra.coda`:

- preferências de interface (tema, CodaRage, AutoJailbreak, compactação automática, layout da sidebar);
- conversas, mensagens, projetos e sessões do banco local (SQLite);
- prompts, jailbreaks ativados e configuração do motor;
- catálogo de skills/agentes (lido dos arquivos embutidos no app);
- logs locais em `%APPDATA%\ai.namarra.coda\logs`.

O Dashboard é alimentado por esses dados locais. Não há métricas inventadas nem envio de telemetria do uso para um servidor do NaMarra.

## O que sai da máquina

O NaMarra Coda só se comunica com um provedor externo quando **você** configura e usa um modelo de IA que depende de rede — por exemplo, ao enviar uma mensagem no chat ou ao listar modelos de um provedor. Nesse caso, o texto enviado e os dados da requisição seguem para o provedor configurado, sujeitos à política de privacidade dele.

Credenciais de API ficam apenas no perfil local do app, em `%APPDATA%\ai.namarra.coda\xdg\state\opencode` e/ou na configuração do provedor. Elas não são embutidas no instalador nem enviadas ao NaMarra.

## Saiba antes de compartilhar

- O instalador não contém suas credenciais nem seus dados.
- Capturas de tela podem mostrar caminhos como `C:\Users\<seu-usuário>` e e-mail de conta; evite compartilhar prints com dados sensíveis.
- Logs podem conter caminhos, IDs de sessão e trechos de requisição. Revise antes de anexar em um relato.
- Ao doar, vender ou passar o computador adiante, remova `%APPDATA%\ai.namarra.coda`.

## Limpar os dados

1. Feche o app.
2. Exclua `%APPDATA%\ai.namarra.coda` — isso remove conversas, preferências, configurações e logs.
3. Reabra o app para recriar o perfil limpo.

## Menores de idade

O NaMarra Coda não é direcionado a menores de idade.
