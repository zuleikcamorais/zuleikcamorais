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

| Funcionalidade | Objetivo | Estágio documentado |
| --- | --- | --- |
| Trilha de aprendizagem | Organizar módulos por semana e exibir progresso | Visível nas capturas |
| Catálogo de materiais | Exibir objetivos, tipos de arquivos e respectivas origens | Visível nas capturas |
| Busca | Disponibilizar acesso à pesquisa | Controle visível; funcionamento não testado |
| Consulta a conteúdos | Facilitar a recuperação de conhecimento previamente estudado | Experiência apresentada no protótipo |
| Revisão | Apoiar a retomada de conceitos | Experiência apresentada no protótipo |
| Prática com feedback | Apoiar a aplicação de conhecimentos | Experiência apresentada no protótipo |
| Referências às fontes | Permitir a conferência das respostas | Proposta |
| Sinalização de ausência de informação | Evitar respostas sem apoio nos materiais | Proposta |
| Podcasts de revisão | Explorar formatos alternativos de aprendizagem | Evolução proposta |
| Mensagens na plataforma | Explorar apoio à interação | Evolução proposta |

A tabela descreve o escopo registrado pela equipe; não constitui auditoria funcional da versão atualmente hospedada.

## 4. Demonstração

[Acessar o protótipo original](https://reporeprograma.vercel.app/).

### Evidências da interface original

Capturas fornecidas pela participante em 14 de dezembro de 2026, em modo demonstração, mostram a tela **Minha trilha**:

- Indicador de progresso (0 de 9 etapas concluídas, 0% no exemplo).
- Navegação por semanas (S1 a S6 visíveis).
- Módulo Fundamentos de Python, com objetivos de aprendizagem.
- Catálogo de materiais por tipo: Notebook (Jupyter) e Slides (PDF), com nome do arquivo, origem e indicação de Educadora / Coordenação.
- Botão de busca e navegação inferior entre Trilha, Consultar e praticar e Sair.

A presença dos controles é evidência visual, não teste de funcionamento. As imagens ainda não estão anexadas ao repositório.

### Identidade visual

Paleta aproximada extraída das capturas originais (JPEG), não tokens oficiais do CSS:

| Uso | Cor |
| --- | --- |
| Fundo lilás suave | `#F3EBF3` |
| Superfícies brancas | `#FFFFFF` |
| Barra de progresso lilás | `#DDCFE1` |
| Destaques | Roxo e lilás |
| Texto | Preto arroxeado |

Preservar a identidade original nas futuras capas, diagramas e galeria. Não utilizar imagens simuladas como evidências do produto.

## 5. Equipe e conquista

A equipe conquistou o campeonato no Meetup Challenge da {reprograma}, em 7 de novembro de 2026.

| Integrante | Perfil profissional |
| --- | --- |
| Zuleica Morais Firmino | [LinkedIn](https://www.linkedin.com/in/zuleica-morais-firmino-117b3319/) · [GitHub](https://github.com/zuleikcamorais) |
| Karen Costa | Link a confirmar |
| Alexsandra Moura | Link a confirmar |
| Tatiana Dinato | Link a confirmar |
| Mirasnava | Link a confirmar |

O Repô é uma construção coletiva. Os créditos da concepção e do protótipo são compartilhados pela equipe.

O registro da premiação consta no portfólio da participante; fotos, certificados ou publicação oficial da conquista ainda precisam ser incorporados e verificados.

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
| 1 | Documentação, galeria e evidências | Em andamento |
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

Ainda não há resultados de validação documentados neste repositório.

## 11. Evolução e propriedade intelectual

A eventual evolução para MVP ou startup depende de alinhamento entre as integrantes, definição de direitos sobre os ativos e autorização de uso dos materiais. Este estudo de caso não concede licença de uso do código original nem reivindica autoria individual sobre o produto coletivo.

---

**Histórico:** registro inicial em 8 de novembro de 2026; documentação ampliada em 14 de dezembro de 2026.
