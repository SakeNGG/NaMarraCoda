# Instalação — NaMarra Coda 1.1.4

Guia passo a passo para instalar, abrir e remover o NaMarra Coda no Windows.

## 1. Requisitos

| Item | Mínimo | Recomendado |
|---|---|---|
| Sistema operacional | Windows 10 x64 | Windows 11 x64 |
| Memória RAM | 4 GB | 8 GB |
| Espaço em disco | 2 GB livres | 4 GB livres |
| Tela | 1280 × 720 | 1920 × 1080 |
| Rede | somente para os provedores de IA que você configurar | — |

## 2. Baixar

1. Abra a página de Releases do repositório.
2. Baixe o asset **`NaMarraCoda-Setup.exe`** (≈ 1,15 GB / 1.235.739.648 bytes).
3. Baixe também o `SHA256SUMS.txt`, quando disponível na Release.

## 3. Conferir a integridade (opcional, recomendado)

Abra o PowerShell na pasta onde o arquivo foi baixado e rode:

```powershell
Get-FileHash .\NaMarraCoda-Setup.exe -Algorithm SHA256 | Format-List
```

O hash precisa ser exatamente:

```text
120DD634954D7A68D4F733DF110FF3017D11D4ED78328C778DD3AEF28226E3A5
```

Se não bater, apague o arquivo e baixe novamente.

> Dica: se o Windows SmartScreen exibir um aviso ao abrir um instalador recém-baixado, use **Mais informações → Executar assim mesmo**. O instalador não é assinado com certificado comercial.

## 4. Instalar

1. Dê dois cliques em `NaMarraCoda-Setup.exe`.
2. Aguarde a extração do pacote (o progresso aparece na janela do instalador).
3. Ao concluir, o app abre e os atalhos são criados:
   - **NaMarra Coda** na Área de Trabalho;
   - **NaMarra Coda** no Menu Iniciar;
   - **NaMarra Coda CLI** no Menu Iniciar.

Instalação silenciosa (sem interface):

```powershell
Start-Process .\NaMarraCoda-Setup.exe -ArgumentList "/silent" -Wait
```

## 5. Onde o app instala e guarda dados

| O quê | Caminho |
|---|---|
| Instalação | `%LOCALAPPDATA%\Programs\NaMarraCoda` |
| Executável principal | `%LOCALAPPDATA%\Programs\NaMarraCoda\NaMarraCoda.exe` |
| CLI | `%LOCALAPPDATA%\Programs\NaMarraCoda\shortcuts\namarra.cmd` |
| Perfil e dados | `%APPDATA%\ai.namarra.coda` |
| Config do motor | `%APPDATA%\ai.namarra.coda\xdg\config\opencode` |
| Banco local | dentro de `%APPDATA%\ai.namarra.coda\xdg` |
| Logs | `%APPDATA%\ai.namarra.coda\logs` |

## 6. Primeiro uso

1. Abra o **NaMarra Coda**.
2. O tema padrão já vem aplicado: **NaMarra** (verde sobre preto).
3. Configure o provedor/modelo de IA nas configurações do app (credenciais ficam somente na sua máquina, no perfil `%APPDATA%\ai.namarra.coda`).
4. Vá em **Dashboard** para ver o uso local ou em **Área de trabalho** para começar a conversar.
5. Em **Configurações → Marketplace**, escolha prompts/jailbreaks e use “Ativar” ou “Usar no chat”.
6. Em **Configurações → Skills e agentes**, busque entre as 4.779 skills indexadas.

## 7. Atualizar

1. Feche o NaMarra Coda.
2. Baixe o instalador da versão mais recente na página de Releases.
3. Execute `NaMarraCoda-Setup.exe` normalmente.
4. Seus dados em `%APPDATA%\ai.namarra.coda` são mantidos.

## 8. Desinstalar

1. Feche o NaMarra Coda. Se houver processos restantes do próprio app em segundo plano, encerre-os antes de continuar.
2. Exclua a pasta `%LOCALAPPDATA%\Programs\NaMarraCoda`.
3. Exclua os atalhos **NaMarra Coda** e **NaMarra Coda CLI** da Área de Trabalho e do Menu Iniciar.
4. Para apagar também preferências, sessões, logs e configurações locais, exclua `%APPDATA%\ai.namarra.coda`.

> Não há desinstalador separado; o processo acima remove tudo o que o instalador cria.

## 9. Problemas comuns

| Sintoma | O que verificar |
|---|---|
| Instalador não abre | Confira se baixou os 1.235.739.648 bytes completos e se o SHA-256 bate. |
| SmartScreen bloqueia | “Mais informações → Executar assim mesmo”. |
| App não abre | Verifique se há processo antigo do app aberto e tente encerrar pelo Gerenciador de Tarefas. |
| Dashboard vazio | É normal em instalação nova: os números aparecem depois das primeiras conversas. |
| Modelo não responde | Revise a configuração do provedor/modelo e a conexão de rede. |
| Chat responde fora do tema | Em `Configurações → Geral → Aparência`, selecione **NaMarra**. |

## 10. Logs e diagnóstico

- Página **Suporte** dentro do app: versão, caminhos e ações de diagnóstico.
- Logs: `%APPDATA%\ai.namarra.coda\logs`.
- Ao relatar um problema, informe: versão (canto inferior da sidebar), passo a passo do que aconteceu, mensagem de erro e o trecho relevante do log — nunca anexe chaves de API.
