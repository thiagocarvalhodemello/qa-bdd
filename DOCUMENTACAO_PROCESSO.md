# Documentação – Portal QA portátil (BDD / Step by Step → OpenText)

## 1. Objetivo
Um único arquivo HTML (`portal-qa.html`, sem servidor, sem internet, sem dependências) que monta cenários de teste a partir dos fluxos dos TXT, permite preencher os dados do teste (SKU, quantidade, CPF, valores etc.) e gera o texto pronto para colar no **OpenText** (ALM / Octane). Também exporta os cenários em um HTML com botões de copiar.

## 2. Análise dos TXT da raiz
| Arquivo | Plataforma | Conteúdo |
|---|---|---|
| `Fluxo Bluebird - Linx Mobile.txt` | Mobile | Login, pré-atendimento, devolução, cliente, produto/showrooming, descontos, ticket presente, caixa, pagamentos (Dinheiro, POS Manual, TEF débito/crédito, Gift Card, QR Linx, Vale Troca), cashback, nota, cancelamento |
| `Fluxo PDV - LinxPos-e.txt` | PDV | Login, resgate/anula venda (Ticket, Pré-Vendas, Orçamentos, OMS), cliente, devolução/troca |

**Convenção dos TXT** (usada pelo portal):
- `- texto` → **ação** do testador.
- `- ? texto` → passo **opcional/condicional** (ação) ou **verificação**. O portal decide: frases como "Exibe…", "É exibido…", "Abre…", "O pedido é…" viraram **Resultado Esperado**; as demais, ação opcional (desmarcável).
- `{Botão}cor` → botão clicado, `**negrito**`/`__sublinhado__` → campos/elementos. No portal viram texto entre aspas.
- `###### FLUXO X ####` → um **fluxo** reutilizável (biblioteca do portal). Linhas `>>>PULAR PARA…<<<` viraram a ordem dos blocos, escolhida por você.

## 3. Padrão OpenText adotado
Pelo uso padrão do OpenText (ALM Test Plan / Octane):
- **Step by Step** → *Design Steps* com 3 colunas: **Step Name** (`Passo 01…`), **Description** (ação) e **Expected Result** (resultado esperado, vários agrupados no mesmo passo).
  O botão copia a tabela em formato TSV (com aspas para quebras de linha), que pode ser colado direto na grade de passos/Excel.
- **BDD** → Gherkin em português: `Funcionalidade`, `Cenário`, `Dado` (login/pré-condição), `Quando` (ações), `Então` (resultados), `E` (continuação).
- **Título** do cenário é separado do corpo (campo *Name* do teste), com botão próprio.

> Premissa: o formato exato de importação pode variar conforme a versão/configuração da sua instância. Se o seu OpenText usar outras colunas ou palavras-chave, ajuste `tsv()` e `bddText()` no HTML.

## 4. Como usar
1. Abra `portal-qa.html` no navegador (duplo clique).
2. **Dados do cenário**: título, feature, plataforma (Mobile/PDV), modelo (BDD ou Step by Step) e pré-condição.
3. **Fluxos**: clique nos botões para adicionar na ordem desejada; use ↑ ↓ ✕; expanda o bloco para desmarcar passos que não se aplicam. "Passo livre" aceita texto próprio (`=` no início = resultado esperado).
4. **Itens**: informe SKU e quantidade de cada item; fluxos "por item" são repetidos para cada linha.
5. **Dados do teste**: campos (CPF, valor, parcelas, NSU, gerente…) aparecem conforme os fluxos escolhidos. Campo vazio permanece como `<campo>` no texto.
6. A **pré-visualização** mostra o resultado; use **Copiar título**, **Copiar BDD** ou **Copiar tabela**.
7. **Salvar** guarda no navegador. **Backup/Importar JSON** leva cenários a outro computador.
8. **Exportar HTML** gera `cenarios-qa-AAAA-MM-DD.html` com todos os cenários: título com botão de copiar separado, e abaixo BDD (copiar) ou Step by Step (copiar tabela, ou cada Description/Expected Result).

## 5. Estrutura técnica
- Arquivo único: HTML + CSS + JS puro.
- `FLOWS`: biblioteca de fluxos (sintaxe: `texto` ação, `?texto` opcional, `=texto` esperado, `{{campo}}` dado).
- `FIELDS`: rótulos dos campos de dados.
- `compile()` → lista de passos; `bddText()` / `stepRows()+tsv()` → formatos de saída.
- Para **adicionar um fluxo novo**: inclua uma linha `F('id','Mobile|PDV','Nome',[passos],{repeat:1?,cat:'given'?})` em `FLOWS` e, se usar um campo novo, um rótulo em `FIELDS`.

## 6. Limitações / próximos passos
- Fluxos transcritos manualmente dos TXT; os TXT não são lidos em tempo de execução (para manter o arquivo portátil).
- Classificação ação × esperado das linhas `?` é por convenção; revise no bloco (checkbox) e use passo livre para ajustes.
- Possíveis evoluções: Scenario Outline com tabela de exemplos, exportação CSV/XLSX nativa, tags (`@smoke`).
