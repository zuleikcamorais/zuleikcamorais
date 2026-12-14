# 🏆 Repô — bibliotecária digital com inteligência artificial

**Equipe campeã do Meetup Challenge da {reprograma} — 7 de novembro de 2026.**

> O material já existe. O que falta é achar.

[Explorar demonstração](https://reporeprograma.vercel.app/) · [Voltar ao portfólio](../../README.md)

**Área:** EdTech · IA aplicada à educação · Gestão do conhecimento  
**Maturidade:** protótipo demonstrativo com dados fictícios.

## 1. Origem e problema

Alunas e egressas encontram conteúdos de formação distribuídos entre slides, PDFs, notebooks e repositórios. Recuperar uma explicação para aplicar em um projeto, preparar uma entrevista ou resolver um problema no trabalho pode exigir uma busca demorada.

O Repô nasceu durante o Meetup Challenge da {reprograma}, a partir dessa necessidade de recuperar, compreender e aplicar conhecimentos já estudados.

## 2. Proposta de valor

Uma bibliotecária digital com IA que reúne consulta a conteúdos educacionais, revisão e prática com feedback. A proposta é facilitar a autonomia na aprendizagem sem substituir educadoras.

## 3. Funcionalidades e escopo

**Verificação funcional em 14 de dezembro de 2026** na aplicação hospedada, com conta fictícia (`demo@example.com`). As evidências são do protótipo demonstrativo, não de um serviço de produção.

| Funcionalidade | O que foi observado | Situação |
| --- | --- | --- |
| Acesso | Entrada com e-mail fictício; recuperação de senha e envio de link retornam avisos de demonstração | Demonstrativo; sem autenticação real ou envio de e-mail |
| Minha trilha | 6 semanas, 9 etapas, cartões e indicador de progresso | Navegação verificada |
| Catálogo de materiais | Objetivos, tipos, nomes de arquivos, origens e responsáveis pela curadoria | Exibido; disponibilidade/autorizações dos arquivos originais não auditadas |
| Revisão | Resumo do conceito, exemplo, conceitos relacionados e referência à fonte | Verificado |
| Bibliotecária / busca | Consulta digitada ou por sugestões de perguntas; comparação lexical com a planilha | Verificado; relevância variável |
| Rastreabilidade | Retorno com etapa, explicação, exemplos e indicação da fonte | Verificado no protótipo |
| Fora do escopo | Aviso de assunto não encontrado e resposta histórica separada | Verificado com consulta sobre PyTorch |
| Tutora / prática | Seleção de conceito, enunciado, tentativas, correção por critérios fixos, orientação e histórico | Verificado com respostas completa e parcial |
| Utilidade da consulta | Controles “Ajudou” / “Não ajudou”, com confirmação de registro local | Ambos verificados |
| Progresso | Etapa concluída após atender todos os critérios; indicador passou de 0% a 11% | Verificado |
| Curadoria humana | Tratamento de Exceções (3.2) e Pipelines de RAG (6.1) sinalizados como pendentes; prática indisponível | Verificado |
| Privacidade e saída | Aviso de armazenamento local, sair mantendo progresso ou reiniciar | Avisos e saída mantendo progresso verificados |
| Podcasts e mensagens | Formatos alternativos e interação na plataforma | Evolução proposta; não observados nesta versão |

> **Importante:** esta versão não conecta IA generativa. A busca compara palavras da pergunta com os conceitos/materiais da planilha; a tutora utiliza critérios fixos. A proposta de bibliotecária com IA é a visão de evolução, não uma integração já implementada.

### Trilha demonstrada

| Semana | Módulo | Etapas |
| --- | --- | --- |
| 1 | Fundamentos de Python | 1.1 Variáveis e Tipos; 1.2 Estruturas Condicionais |
| 2 | Estruturas de Dados | 2.1 Dicionários (dict) |
| 3 | Funções e Modularização | 3.2 Tratamento de Exceções (prática pendente) |
| 4 | Análise de Dados com Pandas | 4.1 DataFrames no Pandas; 4.2 Tratamento de Nulos (NaN) |
| 5 | Engenharia de Prompts & IA | 5.1 Few-Shot Prompting; 5.2 Alucinação em LLMs |
| 6 | Projeto Final & Transição | 6.1 Pipelines de RAG (prática pendente) |

## 4. Demonstração e evidências

[Acessar o protótipo original](https://reporeprograma.vercel.app/) · [Galeria completa e roteiro de verificação](EVIDENCIAS.md)

Capturas reais do navegador em 14/12/2026, preservando integralmente cores, ilustrações e layout do Repô. Os dados de teste são fictícios.

### Jornada de aprendizagem

| Minha trilha | Bibliotecária |
| :---: | :---: |
| <img src="assets/02-minha-trilha.jpg" alt="Trilha semanal com objetivos, catálogo e progresso inicial" width="450"> | <img src="assets/10-busca-conceito.jpg" alt="Busca por variáveis e tipos com explicação, exemplo e fonte" width="450"> |
| **Organizar:** semanas, materiais e cartões. | **Consultar:** resultados fundamentados nos registros da base demonstrativa. |
| **Tutora** | **Feedback e progresso** |
| <img src="assets/04-tutora-atividade.jpg" alt="Tutora com atividade e campo de resposta" width="450"> | <img src="assets/05-feedback-aprovado.jpg" alt="Feedback com dois critérios atendidos, próximo passo e fonte" width="450"> |
| **Praticar:** exercício relacionado ao conceito. | **Aprender:** critérios, explicação e orientação, sem nota. |

### Evidências de responsabilidade e curadoria

| Resposta fora do escopo | Curadoria humana |
| :---: | :---: |
| <img src="assets/09-fora-escopo.jpg" alt="Aviso de conteúdo não encontrado para pergunta sobre PyTorch" width="450"> | <img src="assets/13-semana-6-aprovacao.jpg" alt="Pipelines de RAG com revisão pendente da educadora e prática bloqueada" width="450"> |
| A busca evita apresentar explicação não cadastrada nesse caso observado. | A prática permanece bloqueada até aprovação da educadora. |

### Identidade visual

Paleta aproximada obtida por amostragem das capturas JPEG originais, **não** tokens oficiais do CSS:

| Uso | Cor aproximada |
| --- | --- |
| Fundo lilás suave | `#F3ECF4` |
| Roxo principal (botões) | `#7F459A` |
| Cartões lilás | `#E9DCF0` |
| Cartões amarelo-creme | `#FCF0D8` |
| Feedback positivo | `#E2F2E8` |
| Superfícies | `#FFFFFF` |
| Texto e contornos escuros | `#1D1524` |

As capturas não foram redesenhadas nem substituídas por imagens simuladas.

## 5. Equipe e conquista

🏆 **Equipe campeã do Meetup Challenge da {reprograma} — 7 de novembro de 2026.**

A composição abaixo foi conferida diretamente nas marcações da [publicação de Zuleica sobre a conquista no LinkedIn](https://lnkd.in/p/d4j4S7bF).

| Integrante | Perfil profissional |
| --- | --- |
| Zuleica Morais Firmino | [LinkedIn](https://www.linkedin.com/in/zuleica-morais-firmino-117b3319/) · [GitHub](https://github.com/zuleikcamorais) |
| Karen Costa | [LinkedIn](https://www.linkedin.com/in/karen-costa-maio91/) |
| Alexsandra Moura | [LinkedIn](https://www.linkedin.com/in/alexsandramoura/) |
| Tatiana Dinato | [LinkedIn](https://www.linkedin.com/in/tati-dinato/) |
| Miroslava Godoy | [LinkedIn](https://www.linkedin.com/in/mirosgodoy/en/) |

O Repô é uma construção coletiva. Os créditos da concepção e do protótipo são compartilhados pela equipe; a lista acima registra a autora da publicação e as quatro companheiras marcadas nela.

### Evidências e reconhecimento público

| Registro | O que documenta |
| --- | --- |
| [Publicação de Zuleica Morais Firmino: Somos campeãs do Meetup Challenge](https://lnkd.in/p/d4j4S7bF) | Relato da conquista, contexto do desafio, proposta do Repô, imagens da publicação e reconhecimento às colegas. Inclui comentário de Karen Costa sobre a colaboração e a vitória. |
| [Anúncio institucional do Meetup Challenge pela {reprograma}](https://pt.linkedin.com/posts/reprogramabr_reprograma-mulheresemtecnologia-hackathon-activity-7520537108474716161-SLcI) | Confirma a organização do evento, a data de 7 de novembro, o formato multidisciplinar e o objetivo de criar protótipos para necessidades da comunidade. |
| [Página institucional da {reprograma} no LinkedIn](https://www.linkedin.com/company/reprogramabr/) | Referência à organização responsável pelo desafio. |

**Nota de evidência:** a postagem da participante confirma seu relato da vitória e permite verificar os créditos. O anúncio institucional comprova a realização prevista do evento, mas não anuncia o resultado. Uma publicação institucional específica da premiação ou certificado oficial não foi localizado até 14/12/2026.

## 6. Minha contribuição

Participei inicialmente do squad de Dados e, depois, de uma equipe multidisciplinar na construção coletiva da solução e na apresentação do protótipo. Contribuí com a perspectiva de educadora e aluna de tecnologia para discutir a dificuldade de recuperar conteúdos e aplicá-los em situações reais.

Competências mobilizadas: identificação de necessidades, colaboração multidisciplinar, concepção de soluções de IA para educação, prototipação, comunicação de propostas e atenção à supervisão humana.

## 7. Arquitetura conceitual proposta

```mermaid
flowchart LR
 A[Materiais autorizados] --> B[Curadoria educacional]
 B --> C[Base de conhecimento]
 D[Aluna ou egressa] --> E[Interface Repô]
 E --> F[Consulta assistida por IA]
 C --> F
 F --> G[Resposta com referências]
 G --> D
```

Este diagrama representa uma arquitetura desejada, não a implementação técnica auditada. O código-fonte original não está incluído neste repositório.

## 8. IA responsável e privacidade

Na demonstração, a interface informa que e-mail, progresso e avaliações ficam no navegador. A coleta sem nome ou e-mail para análise pedagógica é uma proposta para a versão real, não um sistema implementado nesta versão. A declaração de privacidade foi visualizada; não foi auditada tecnicamente.

- Utilizar materiais reais somente com autorização e curadoria.
- Priorizar respostas fundamentadas e identificação de fontes.
- Sinalizar ausência de informação na base.
- Manter revisão e supervisão humana.
- Evitar exposição desnecessária de dados pessoais.

Esses princípios são requisitos propostos para evolução, não certificação de conformidade do protótipo.

## 9. Roadmap proposto

| Etapa | Entrega | Status |
| --- | --- | --- |
| 0 | Protótipo e apresentação no desafio | Concluída |
| 1 | Documentação e galeria de interface com verificação demonstrativa | Concluída (14/12/2026); galeria, relato público da conquista e perfis da equipe incorporados; anúncio institucional do resultado ainda não localizado |
| 2 | Entrevistas com alunas e egressas | Planejada |
| 3 | Piloto com materiais autorizados | Planejada |
| 4 | Avaliação de respostas e aprendizagem | Planejada |
| 5 | Estudo de viabilidade e modelo de negócio | Planejada |

## 10. Validação e indicadores propostos

- Tempo para localizar um conteúdo relevante.
- Percentual de respostas corretamente fundamentadas.
- Utilidade percebida das fontes e do feedback.
- Satisfação das participantes e intenção de reutilização.
- Desempenho em atividades de aprendizagem antes e depois do piloto, quando viável.

A [verificação exploratória do protótipo](EVIDENCIAS.md) registra resultados funcionais de uma sessão de demonstração, não resultados de pesquisa com usuárias. Ainda não há dados de piloto ou métricas de impacto documentados.

## 11. Evolução e propriedade intelectual

A eventual evolução para MVP ou startup depende de alinhamento entre as integrantes, definição de direitos sobre os ativos e autorização de uso dos materiais. Este estudo de caso não concede licença de uso do código original nem reivindica autoria individual sobre o produto coletivo.

---

**Histórico:** registro inicial em 8 de novembro de 2026; documentação ampliada em 14 de dezembro de 2026; verificação funcional e 15 capturas reais adicionadas na mesma data.
