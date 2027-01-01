# Ditado por voz — NaMarra Coda

O NaMarra Coda transcreve sua fala em **português do Brasil** direto para o composer, usando **`whisper.cpp` local**. O áudio é processado no seu computador e não é enviado ao NaMarra nem ao provedor de IA.

## O que o app usa

| Item | Valor |
|---|---|
| Motor | `whisper.cpp` (local) |
| Idioma | Português (pt-BR) |
| Modelo principal | `ggml-large-v3-turbo-q5_0.bin` |
| Status ideal | **Pronto** e binário **Encontrado** |
| Onde ver o status | **Configurações › Recursos › Ditado por voz** |

O instalador já inclui o motor e os modelos locais de ditado. Se o cartão mostrar **Configurar** em vez de **Pronto**, veja "Solução de problemas" abaixo.

## Como ditar

1. Abra a **Área de trabalho** e clique no botão de **microfone** na barra de ferramentas do prompt (ícone de microfone ao lado de **Melhorar**).
   - Alternativa: abra **Configurações › Recursos › Ditado por voz** e clique em **Falar agora**.
2. Na primeira vez, permita o acesso ao microfone se o Windows ou o app pedirem.
3. Fale normalmente. O app mostra **Ouvindo**, o tempo da gravação e os **parciais** do texto conforme você fala.
4. A gravação **para sozinha quando você faz uma pausa** e o texto final é inserido no composer.
5. Revise o texto, faça ajustes se quiser e envie a mensagem normalmente.

### Controles durante o ditado

- **Parar:** encerra a gravação na hora e transcreve o que já foi falado.
- **Cancelar:** descarta a gravação sem inserir texto.
- **Microfone** novamente: também interrompe o ditado em andamento.

### Depois de ditar

O texto entra no campo do composer e **não é enviado sozinho**. Você pode:

- editar o texto normalmente;
- usar **Melhorar** para o modelo conectado reescrever o prompt (se a IA falhar, o app usa organização local);
- usar **Desfazer** para restaurar o texto anterior à melhoria;
- enviar quando estiver satisfeito.

## O que esperar dos parciais

- O primeiro parcial costuma aparecer cerca de **1 segundo** após você começar a falar.
- Os parciais seguintes são atualizados a cada **~0,8 segundo** enquanto você continua falando.
- A transcrição final é entregue de forma rápida depois da pausa.
- Em falas longas, o texto parcial pode ser corrigido algumas vezes até a versão final — isso é normal.
- Se o modelo principal não estiver disponível, o app pode usar um modelo base mais curto como reserva, com transcrição um pouco menos precisa.

## Privacidade

- A transcrição acontece **localmente**. O áudio capturado pelo microfone não sai do seu computador.
- O texto só segue para o provedor de IA se você clicar em **Melhorar** (usa o modelo conectado) ou **enviar** a mensagem.
- O NaMarra Coda não grava suas conversas de voz em servidores do NaMarra.

## Solução de problemas

| Situação | O que fazer |
|---|---|
| O cartão de ditado mostra **Configurar** | O motor ou o modelo local está ausente ou corrompido. Reinstale o NaMarra Coda com o instalador oficial da versão 1.1.10 (Primeira Beta) ou mais recente e clique em **Verificar de novo**. |
| Nada acontece ao clicar no microfone | Confira se o Windows reconhece um microfone em **Configurações do Windows › Privacidade e segurança › Microfone** e se o app tem permissão de acesso. |
| O texto não aparece / está vazio | Verifique se o microfone não está mudo, se a entrada correta está selecionada no Windows e se você falou alto o suficiente antes de pausar. |
| Primeiro parcial demora | Na primeira vez, o motor local leva alguns instantes para aquecer. As próximas falas tendem a responder mais rápido. |
| Parciais errados, mas o final bom | Continue falando até o fim: os parciais são intermediários e costumam ser corrigidos na transcrição final. |
| **Melhorar** não funciona | O botão usa o modelo conectado; verifique o provedor/modelo em **Configurações › Menu do app › Provedores**. O texto original é preservado se a melhoria falhar. |
| Voz com muito ruído | Aproxime o microfone e tente um ambiente mais silencioso; modelos locais reduzem erros com fala clara e pausas naturais. |

Se o problema continuar, abra **Suporte › Recarregar interface** e, se necessário, fale com a comunidade em [discord.gg/rBjAaj5ZVa](https://discord.gg/rBjAaj5ZVa).
