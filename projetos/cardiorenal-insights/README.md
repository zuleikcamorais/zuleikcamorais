# CardioRenal Insights — evidência de mundo real em saúde cardiovascular

**Study-a-thon RWE Brasil 2026 | Time 14 — Biohacking | 5–9 de dezembro de 2026**

Projeto coletivo de ciência de dados e visualização, desenvolvido na maratona organizada pela Dasa, com apoio da ABSS, Precision Data e Myralis. Este case documenta a contribuição profissional de Zuleica Morais e os resultados agregados do trabalho, sem reivindicar autoria exclusiva.

[Dashboard original da equipe](https://cardiorenal-insights.lovable.app/) · [Insuficiência cardíaca](https://cardiorenal-insights.lovable.app/insuficiencia-cardiaca)

## Problema e objetivo
A utilização hospitalar pode diferir entre pacientes com insuficiência cardíaca e registros prévios de doença renal crônica (DRC). O desafio foi transformar registros administrativos do SUS em uma pergunta investigável e em evidência descritiva compreensível para diferentes públicos.

## Minha contribuição
- Liderança e coordenação do Time 14, planejamento do sprint e alinhamento das entregas.
- Estruturação da pergunta PICOT, definição inicial das janelas temporais e preparação da lógica exploratória em Google Colab.
- Consolidação do pôster científico, revisão de coerência entre narrativa, números e dashboard.
- Evolução pós-evento do storytelling, com protótipo narrativo V3 em HTML, CSS e JavaScript.

**Créditos do projeto coletivo:** Zuleica Morais, Laércio Simões e Karen Costa (conforme pôster final). Laércio contribuiu com revisão metodológica e análise; Karen com o dashboard. A concordância prévia da equipe foi informada por Zuleica em 22/12/2026; a formalização documental consta na [matriz CRediT](CONTRIBUTORS.md), sem assinatura individual desta versão.

**Portfólios:** [Zuleica](https://github.com/zuleikcamorais) · [Laércio](https://github.com/laerciosimoes) · [Karen](https://github.com/karen-costa-dev).

[Repositório técnico do Laércio](https://github.com/laerciosimoes/CardioRenal-Insights) · [Governança de autoria](GOVERNANCE.md) · [Citação científica](CITATION.cff)

## Método e evidência
Coorte retrospectiva exploratória, usando registros desidentificados da Nexus Cardiometabólico (SIA/SUS e SIH/SUS, 2022–2025). Primeiro registro ambulatorial elegível observado de insuficiência cardíaca (CID-10 I50) em 2023–2024; exposição: registro prévio de DRC (N18) nos 12 meses completos anteriores; desfecho: ao menos uma internação por qualquer causa nos 12 meses completos posteriores. O mês-índice fica fora das janelas.

| Grupo | Internados | Elegíveis | Proporção |
| --- | ---: | ---: | ---: |
| Com registro prévio de DRC | 293 | 810 | 36,17% |
| Sem registro prévio de DRC | 8.537 | 43.343 | 19,70% |
| Total | 8.830 | 44.153 | — |

Diferença bruta de aproximadamente **16,5 pontos percentuais** (16,48 a partir das contagens; a V3 preserva 16,47 pela subtração dos percentuais arredondados). O estudo descreve associação, não causalidade. Ausência de registro não equivale à ausência de doença. Não houve ajuste por confundidores; não se demonstrou redução de custos ou efetividade de intervenção. I48 (fibrilação/flutter atrial) foi recorte exploratório complementar; resultados completos não estão consolidados na V3.

## Entregas e evolução
- Pôster científico: *Quando coração e rins se encontram*.
- Dashboard interativo original, narrativa e roteiro de vídeo de até um minuto.
- Notebooks de análise exploratória e documentação metodológica.
- V3 pós-evento: narrativa interativa, comparação por barras, pictogramas e proporção relativa; versão não submetida como entrega original.

## Arquivos deste case

- [Protótipo narrativo V3 (HTML)](cardiorenal-v3.html) — baixe e abra em um navegador para interagir.
- [Tabela agregada I50 (CSV)](data/resultados-agregados-i50.csv).
- [Metodologia](docs/metodologia.md).
- [Governança e roadmap](docs/governanca-e-roadmap.md).
- [Roteiro de apresentação (até 1 min)](docs/roteiro-video.md).
- [Pôster científico final (PDF)](evidencias/Time14_Biohacking_Poster_Final.pdf), com créditos da equipe.
- [Gráfico de internações I50](evidencias/Time14_Grafico_Internacoes_I50.png) — estimativas de intervalos de confiança do material histórico, ainda sem revisão independente.
- [Notebook inicial I48](notebooks/Time14_Nexus_Analise.ipynb) e [perfil exploratório de medicamentos](notebooks/Time14_Perfil_Medicamentos_DRC.ipynb), sem dados brutos e sem outputs por paciente. Esses notebooks não constituem pipeline completo validado para reproduzir a análise final I50.

## Governança e próximos passos
O item 8.4 do edital atribui os materiais às respectivas equipes e autoriza divulgação/reutilização pela organização e apoiadores com crédito. Este case público apresenta apenas síntese, resultados agregados e links já divulgados. Arquivos de pesquisa e fontes de dados não devem ser publicados sem revisão de permissões e autoria. Não é um dispositivo clínico nem recomendação terapêutica.

Próximos passos: confirmar números de I48 e estratificações, recuperar referências completas e código reproduzível, avaliar confundimento e viabilidade de artigo científico com aprovação da equipe. Não houve comprovação de premiação; projeto registrado como participação.

## Referências do trabalho
- Study-a-thon RWE Brasil 2026, edital oficial, itens 1.4, 1.5 e 8.4.
- Precision Data, *Nexus Cardiometabólico — Guia da base e da coorte*, versão 2026.11.
- Oliveira et al., referência metodológica registrada pela equipe: https://doi.org/10.1002/pds.70391 (verificação bibliográfica pendente).
- Pôster final e documentação do sprint do Time 14.

Atualização: 22/12/2026.
