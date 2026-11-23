Este conjunto de dados apresenta a demanda mensal de passageiros das linhas do transporte coletivo metropolitano por ônibus da Região Metropolitana de Belo Horizonte (RMBH), sob gestão da Secretaria de Estado de Infraestrutura, Mobilidade e Parcerias (SEINFRA/MG).

Os dados são consolidados pela Diretoria de Gestão Estratégica de Informações de Transporte Metropolitano e Intermunicipal (DIT) a partir das validações registradas no Sistema de Bilhetagem Eletrônica (SBE). Para cada linha e mês, são informados o total de passageiros transportados e, dentro desse total, as parcelas de passageiros com gratuidade e com integração tarifária.

**Arquivos:** um recurso por mês de referência, com o nome `demanda-mensal-onibus-metropolitano_AAAA-MM` (CSV, separador ponto e vírgula, UTF-8). Granularidade: uma linha por mês e linha de ônibus. Atualização mensal.

**Dicionário de dados**

| Coluna | Tipo (formato) | Descrição |
|---|---|---|
| mes_referencia | string (AAAA-MM) | Mês e ano de referência da demanda. |
| cod_linha | string | Código da linha. Ex.: 1000. |
| demanda_total | integer | Total de passageiros transportados na linha no mês. Inclui gratuidades e integrações. |
| demanda_gratuidade | integer | Passageiros que embarcaram com benefício de gratuidade no mês. |
| demanda_integracao | integer | Passageiros que embarcaram com integração tarifária no mês. |

**Observações**

- Variantes do mesmo código de linha (ex.: 3793 2) estão somadas no código base (3793).
- Estão incluídos os validadores de estações e terminais cadastrados sob gestão da SEINFRA (ex.: TSB, TJN, EBM), identificados pelo respectivo código.
- As alterações e reprocessamentos de cada publicação estão registrados no histórico de alterações abaixo.
