# Repô — galeria de evidências e verificação exploratória

[Voltar à apresentação do projeto](README.md) · [Abrir o protótipo](https://reporeprograma.vercel.app/)

**Data:** 14/12/2026. **Ambiente:** navegador virtual Chrome, Vercel, modo demonstração, conta fictícia `demo@example.com`.

As imagens abaixo são capturas reais da interface original sem reconstrução ou mudança de paleta. A verificação é exploratória: percorremos as seis semanas e os principais fluxos, sem acessar código-fonte, infraestrutura, APIs de terceiros ou dados reais. Não equivale a teste automatizado exaustivo.

## 1. Acesso e transparência

### 01 — Entrada

![Tela de entrada com aviso de demonstração](assets/01-login.jpg)

Entrada com e-mail e senha fictícios. A recuperação informa que nenhum e-mail é enviado; o link de acesso também é simulado. O acesso após término do curso é apresentado na interface como intenção de produto.

### 14 — Privacidade

![Aviso de privacidade](assets/14-privacidade.jpg)

A interface declara armazenamento no navegador e descreve o registro anonimizado de perguntas como proposta para a versão real. A saída oferece manter ou apagar o progresso. Foi testada a opção de manter.

## 2. Trilha e curadoria

### 02 — Minha trilha

![Trilha inicial com seis semanas e nove etapas](assets/02-minha-trilha.jpg)

Navegação semanal e 0 de 9 etapas concluídas no início da sessão.

### 03 — Revisão e indicação da fonte

![Cartão de revisão expandido, exemplo e fonte](assets/03-revisao-fontes.jpg)

A revisão da etapa 1.1 mostra definição, exemplo, conceitos relacionados e material de origem; o cartão passa a “Revisada”.

### 12 — Progresso

![Progresso de uma etapa concluída, 11 por cento](assets/12-progresso.jpg)

Após a resposta correta na etapa 1.1, a trilha mostra 1 de 9 etapas concluídas (11%).

### 13a — Semana 3

![Módulo Funções e Modularização com revisão da educadora pendente](assets/13-semana-3-aprovacao.jpg)

### 13b — Semana 6

![Módulo Projeto Final e Transição com prática bloqueada](assets/13-semana-6-aprovacao.jpg)

As etapas 3.2 e 6.1 têm revisão pendente da educadora. A leitura do cartão permanece disponível; a prática é desabilitada.

## 3. Bibliotecária: busca de conteúdos

### 07 — Consulta

![Bibliotecária com campo de busca e sugestões](assets/07-bibliotecaria.jpg)

### 10 — Busca direta por conceito

![Resultado de variáveis e tipos com fontes e ação de praticar](assets/10-busca-conceito.jpg)

Consulta digitada “variáveis e tipos”: retornou etapa 1.1, definição, exemplo, origem e ação de praticar. A ação abre a Tutora na etapa correspondente.

### 08 — Busca com pergunta histórica

![Resultado lexical e pergunta semelhante no histórico](assets/08-busca-fontes-historico.jpg)

Consulta sobre substituição de valores vazios pela média: a busca retornou primeiro Dicionários (dict), embora a relação sugerida e o histórico trouxessem Tratamento de Nulos (NaN), incluindo o exemplo com `.fillna()`. **Achado de qualidade:** o resultado primário não corresponde bem à intenção da pergunta; priorizar relevância e testar perguntas ambíguas.

### 09 — Fora do escopo

![Mensagem de assunto não encontrado e resposta registrada](assets/09-fora-escopo.jpg)

Pergunta sobre treinamento de rede neural em PyTorch retornou “Não encontrado no material”. A resposta semelhante pré-registrada é distinguida de resposta gerada no momento.

Os controles Ajudou/Não ajudou foram acionados em consultas de teste; ambos confirmaram salvamento neste navegador. Não há evidência de telemetria central.

## 4. Tutora: prática e feedback

### 04 — Atividade

![Tutora e exercício de criação de variáveis](assets/04-tutora-atividade.jpg)

### 05 — Resposta completa

![Feedback positivo, critérios atendidos e indicação da fonte](assets/05-feedback-aprovado.jpg)

Resposta de teste: `idade = 28` e `nome = "Ana"`. A interface registrou 2/2 critérios atendidos, sem nota, e concluiu a etapa.

### 11 — Resposta parcial

![Feedback parcial com três de cinco critérios e orientação de melhoria](assets/11-feedback-parcial.jpg)

Resposta de teste: `if nota >= 7: print("Aprovada")`. A interface registrou 3/5 critérios, indicou a necessidade de usar `and` e incluir a condição de presença, sem concluir a etapa. “Tentar de novo” limpou a resposta e manteve a contagem de tentativas.

### 06 — Histórico

![Feedback com histórico de exemplos expandido](assets/06-historico-feedback.jpg)

Exemplos de dúvidas e feedbacks anteriores são exibidos separadamente do feedback da sessão.

## 5. Matriz de verificação

| Fluxo | Caso | Resultado observado |
| --- | --- | --- |
| Acesso | E-mail fictício e senha | Entrada no modo demonstração |
| Recuperação e link | Acionar ambos | Avisos de que não são enviados |
| Trilha | Navegar S1–S6 | Módulos, objetivos, materiais e cartões renderizados |
| Revisão | Expandir 1.1 e 6.1 | Conteúdo e fontes exibidos; estado de revisada |
| Busca direta | variáveis e tipos | Conceito correspondente |
| Busca por sugestão | tratamento de nulos pela média | Resultado primário impreciso; histórico pertinente |
| Fora do escopo | PyTorch | Não encontrado, sem resposta nova |
| Avaliação de utilidade | Ajudou e Não ajudou | Confirmações de registro local |
| Prática | Acessar via trilha e via consulta | Tutora na etapa correspondente |
| Correção completa | Etapa 1.1 | 2/2, concluída |
| Correção parcial | Etapa 1.2 | 3/5, orientação de melhoria |
| Tentar de novo | Limpar resposta | Campo limpo; tentativa mantida |
| Progresso | Retornar à trilha | 1/9, 11% |
| Curadoria | Etapas 3.2 e 6.1 | Prática desabilitada |
| Privacidade | Abrir aviso | Explicação demonstrativa |
| Saída | Sair mantendo progresso | Retorno à tela de entrada |

## 6. Limitações e recomendações para MVP

1. Melhorar a precisão da recuperação e priorização de conceitos; criar conjunto de perguntas de referência com avaliação humana.
2. Integrar IA generativa somente com acervo autorizado, mecanismos de citação e avaliação de respostas; atualmente a busca é lexical e a correção é por regras.
3. Validar critérios da Tutora com educadoras, inclusive respostas equivalentes e casos limítrofes; não é execução de código nem avaliação pedagógica certificada.
4. Definir tratamento de etapas pendentes no denominador do progresso: duas das nove etapas estão bloqueadas para prática nesta versão.
5. Projetar autenticação, governança de dados, segurança, acessibilidade e persistência para produção; não declarar conformidade ou segurança a partir de avisos de interface.
6. Antes de usar materiais reais, confirmar autorização, curadoria e direitos da equipe.
7. Realizar piloto com alunas/egressas e medir tempo de recuperação, precisão, utilidade e aprendizagem.

As telas não demonstram IA generativa ativa, RAG implementado ou impacto já validado. A conquista do desafio e os créditos coletivos estão registrados no [README do projeto](README.md).
