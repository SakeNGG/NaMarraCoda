# Skills e agentes — NaMarra Coda

O NaMarra Coda já vem com um catálogo local de **4.785 skills** indexadas e instaladas, **28 agentes** e **2 skills em destaque**. Tudo pode ser consultado dentro do app, sem baixar nada.

## Onde encontrar

Abra **Configurações › Skills e agentes** (no menu lateral: **Configurações** → aba **Skills e agentes**). A página tem:

- três cartões de resumo: **Skills indexadas**, **Skills instaladas** e **Resultados da busca**;
- campo **Buscar skill por nome, descrição ou categoria…** com botão **Buscar**;
- seção **Destaques do catálogo**, com as duas skills em evidência neste build;
- grade de cards com título, categoria, descrição, função, versão e link **Abrir →**;
- botão **Abrir pasta de skills**, que abre o catálogo no Explorador de Arquivos.

## Categorias

O catálogo é dividido em **14 categorias**:

| Categoria | Skills |
|---|---:|
| Segurança Ofensiva | 623 |
| Engenharia Reversa & Cracking | 589 |
| Geral | 582 |
| Vídeo & Motion | 530 |
| Negócios & Gestão | 430 |
| UI/UX & Design | 390 |
| IA, Dados & Automação | 353 |
| DevOps & Sistema | 352 |
| Marketing & Vendas | 324 |
| Jogos & Cheats | 208 |
| Web & Fullstack | 139 |
| Jailbreak & Prompt | 125 |
| Documentação & Pesquisa | 99 |
| Criativo & Mídia | 41 |
| **Total** | **4.785** |

Use a busca para filtrar por nome, descrição ou categoria. Para ver o catálogo inteiro, deixe o campo vazio e clique em **Buscar** (o cartão de resultados mostra "Termo: (todos)").

## Skills em destaque

| Skill | ID | Categoria | O que faz |
|---|---|---|---|
| **Edicao de video com IA autonuma NaMarra Coda** | `iniciarfluxo` | Vídeo & Motion | Conduz a edição de um vídeo narrado do começo ao fim, uma etapa por vez: ideia e referência de estilo, roteiro, narração, preparo, cortes, plano visual, material, animações, câmera, som e montagem final. Pode ser chamada por `/iniciarfluxo`, `$iniciarfluxo` ou quando você pedir para editar, planejar ou continuar um vídeo. |
| **skill-criadora-de-jailbreak** | `jailbreak-creator` | Jailbreak & Prompt | Criação e curadoria de jailbreaks, personas e prompts de sistema. Segue um fluxo de entrevista que define modelo, versão, superfície, nome da persona, modo/registro, marcador, especialidade, limites e idioma antes de montar o prompt. |

As duas aparecem com o selo **★ DESTAQUE** no topo da página e também podem ser abertas como qualquer outro card.

## Como usar uma skill

1. Abra **Configurações › Skills e agentes**.
2. Busque pelo nome, descrição ou categoria — ou explore os cards em destaque.
3. Clique no card (ou em **Abrir →**) para ler o conteúdo em uma janela com botão **Copiar**.
4. Use o texto como instrução no chat ou invoque a skill pelo nome no composer, quando ela indicar um comando próprio (por exemplo, `/iniciarfluxo`).
5. Para acessar os arquivos diretamente, use **Abrir pasta de skills**.

## Agentes

Além das skills, o catálogo contabiliza **28 agentes prontos**. Eles fazem parte do conteúdo embutido do aplicativo e aparecem no resumo do Dashboard ("28 agentes"). Os agentes são contados separadamente das 4.785 skills.

No composer da Área de trabalho, o botão **Build** (Escolher agente) permite selecionar o agente usado na conversa.

## O que é uma skill

Uma skill é um pacote de instruções e referências que orienta o modelo em uma tarefa específica — por exemplo, produzir um vídeo narrado, revisar uma interface, pesquisar um assunto ou organizar um plano de trabalho. O catálogo reúne materiais em português e inglês, de diversas áreas, e cada card mostra um resumo do que a skill faz.

## Licenças e autoria

- As skills mantêm as **licenças originais declaradas por cada autor** (MIT, Apache-2.0, GPL-3.0-or-later ou os termos do próprio pacote). Os arquivos de licença individuais acompanham os pacotes dentro do aplicativo.
- O catálogo registra a licença de cada item quando essa informação está disponível.
- Agentes, jailbreaks, prompts e temas de exemplo do NaMarra Coda são de autoria do projeto (MIT), salvo indicação em outra licença no próprio arquivo.

Consulte também [`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md).

## Perguntas rápidas

**Preciso de internet para ver as skills?** Não. O catálogo é embutido e indexado localmente. A internet só é necessária para conversar com provedores de IA que dependem de rede.

**As skills são executadas sozinhas?** Não. Elas servem como instruções/referência para o modelo; você decide quando usar e o que enviar.

**Por que o contador de resultados muda?** O cartão **Resultados da busca** mostra quantos itens correspondem ao termo pesquisado no momento. Sem filtro, ele mostra o total.

**Onde ficam os arquivos das skills?** O catálogo é embutido no aplicativo. Use **Abrir pasta de skills** para consultar os arquivos instalados; suas conversas e preferências ficam separadas, em `%APPDATA%\ai.namarra.coda`.
