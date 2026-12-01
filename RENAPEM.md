# Versão RENAPEM — protótipo único do Portal do Usuário

Protótipo que vai para a oficina: as telas de consulta **mais** o Painel de Gestão, num arquivo só.
Nasceu da Revisão 7 de `fontes/janelas-de-processamento.html` (que já tinha todos os itens
"Entra na RENAPEM" da planilha de decisões) e recebeu, em 01/12/2026, a repaginada pedida pelo Pedro
depois do relatório final dos testes de usabilidade.

| | |
|---|---|
| **Fonte** | `fontes/portal-renapem.html` |
| **Build** | `node gerar-pacote-renapem.mjs` → `deploy-renapem/index.html` |
| **Rodapé** | Versão RENAPEM — dezembro de 2026 |
| **Base** | Revisão 7 do protótipo das entrevistas (não é cópia do `painel-de-gestao.html`, que parou na Revisão 2) |

Os dois protótipos antigos (`janelas-de-processamento.html` e `painel-de-gestao.html`) ficam no
repositório como histórico. Os links do Cloudflare dos dois foram removidos em 26/11/2026.

---

## 1. O que guiou a repaginada

Duas fontes, as duas de novembro de 2026:

- **Relatório dos testes de usabilidade** com 5 redes (IFPA, IFSP, Mato Grosso, Espírito Santo e Piauí).
  O achado que mais pesou aqui: *"o maior obstáculo não é achar a tela e sim ler o número certo —
  os operadores chegam ao lugar certo, mas confundem os indicadores agregados"*. Daí o pedido do Pedro:
  **menos números na tela, só o que importa**.
- **Planilha `decisao_10-11_Janelas_de_Processamento`**, com a decisão item a item.

## 2. O que saiu do protótipo (decisão "fica para depois" ou "descartar")

| Item | O que era | Por que saiu |
|---|---|---|
| 21 | Insights **"Gerados por IA"** no Painel de Gestão | Fica para depois — a geração era simulada e o grupo de IA não entra agora |
| 07 | **Trajetória do estudante** (linha do tempo com cada mudança) | Fica para depois, esforço alto. O que ficou foi o **motivo da alteração** (item 31), na tabela de situação por ciclo |
| 01 | Concentrar **todos** os indicadores agregados no painel | Fica para depois. O painel existe, mas as telas de consulta seguem com os seus cartões |
| 15, 24 | Movimentação entre escolas; filtro de série e terço da EJA | Ficam para depois e nunca entraram no protótipo |
| 22 | "Enviado para pagamento" no lugar de "Aguardando pagamento" | Descartado, para manter o padrão dos outros terminais de consulta |

## 3. O enxugamento, tela a tela

Nada aqui tira informação que as redes usaram nos testes: sai o que era repetido, o que era sempre
zero e o que ninguém leu.

| Tela | Antes | Agora |
|---|---|---|
| Início | 5 cartões de matrícula, 5 células de frequência, 5 de pagamento | 4 cartões (a pendência bancária só aparece quando existe), 3 de frequência e só os incentivos com parcela paga |
| Início | "Total de Matrículas Elegíveis" repetia o cartão "Elegível"; "Não Informada (3 meses)" era subconjunto de "Não Informada" | Os dois saíram |
| Pagamento | 9 cartões de situação, 4 deles sempre zerados | Só as situações com parcela; as vazias viram uma linha de texto |
| Detalhe da janela | 5 blocos: tabela por ciclo, "Resultados obtidos" (que repetia a tabela), parcelas, lista de alteradas no fim | 3 blocos, e a **lista de estudantes subiu** para logo depois da tabela — o relatório mostrou que ninguém chegava até ela |
| Listas | Coluna NIS (utilidade 1,5 de 5 nos testes) | **Código do estudante** no lugar; o NIS volta quando o recorte inclui 2024 e continua aceito na busca (item 10) |
| Comparar | — | Mantido, sem o selo "novo" (item 13) |

**Segunda rodada (01/12), nas telas de janela de processamento:**

| Tela | Saiu | Ficou |
|---|---|---|
| Lista de janelas | A faixa roxa de chamada do "Comparar" (a aba ao lado já tem ícone e destaque) e a coluna "Matrículas processadas", que repete o mesmo número em toda janela do ciclo | Cards de 3 blocos: mês e situação, ciclos afetados, parcelas e valor |
| Lista de janelas | A frase do calendário operacional | Só o (i) e o link "Calendário operacional ↗" (item 18) |
| Detalhe | A faixa do calendário, "Modalidade" e "Rede" do cabeçalho (a modalidade está nas abas, a rede no perfil) | Ciclos afetados, matrículas processadas e parcelas liberadas |
| Detalhe | O parágrafo que explicava "matrículas processadas" e "situação alterada" | A mesma explicação, em (i) no título de cada coluna (item 04) |
| Detalhe | Duas colunas separadas para "passaram" e "deixaram de ser elegíveis", e o segundo botão de cada linha | Tabela de 6 colunas (eram 8), com ↑ e ↓ na mesma célula e um botão por ciclo |
| Detalhe | Matrícula, unidade de ensino e as duas colunas de situação na lista de alteradas | 5 colunas (eram 8): estudante, ciclo, a mudança "de → para" numa célula, motivo e 👁 |
| Detalhe | Os dois parágrafos do aviso de ciclos anteriores | Uma linha, com o resto dentro do "Por que isso acontece?" (item 05) |

## 4. O que entrou de novo

- **Item 10 — busca por código do estudante.** O campo passa a dizer "CPF, nome, matrícula ou código
  do estudante". O NIS continua funcionando na busca, mas sai do destaque.
- **Item 12 — escolher as informações da planilha.** Em cada tela de lista, um bloco recolhido
  *"Escolher as informações da planilha"* com as colunas disponíveis, no espírito do DataSUS. Matrícula,
  CPF, código do estudante e nome vão sempre.
- **Painel de Gestão enxuto** (seção 5).

## 5. Painel de Gestão — uma tela, sem abas

Entrada própria no menu (`#/painel`). Lê **a mesma base das telas de consulta**, então os números batem
com elas por construção — não há uma segunda contabilidade.

- **3 indicadores:** matrículas elegíveis (% da rede), frequência ≥ 80% (% das elegíveis) e valor
  liberado acumulado. Cada um com (i) explicando o que entra na conta.
- **Um gráfico de evolução por janela**, com seletor de assunto (Elegibilidade · Frequência · Pagamento).
  Percentual vira **linha** (a variação é pequena e o que importa é a tendência) e valor vira **barra a
  partir do zero** — barra com escala cortada exagera diferença, e o relatório já mostrou que as redes
  erram ao ler número.
- **Quadro por município:** as 12 maiores redes e o conjunto das demais, com elegíveis, frequência ≥ 80%
  e valor liberado. "Ver estudantes" aparece só nos municípios que têm estudante na amostra, para o
  botão nunca cair numa lista vazia.
- Respeita os filtros de janela, ciclo e modalidade, como as outras telas.

A repartição por município é determinística e fecha a soma exata (maior resto), com um desvio fixo por
município na frequência para o recorte ter o que mostrar.

## 6. Conferência (01/12/2026, no navegador)

465 telas percorridas — 6 telas × janela × ciclo × modalidade, os 3 assuntos do painel, os 6 detalhes de
janela e o 👁 de todos os estudantes — sem erro de JavaScript, sem "NaN", sem resto dos textos removidos
e sem tabela rolando na horizontal em 1366 px. Os cartões de matrícula fecham (rede = elegível +
pendência + indefinida + não elegível) em todos os recortes.

## 7. Seletor de issues

Na faixa preta do topo há um seletor com as **21 issues** levadas ao board
(`nees/pe-de-meia/pdm-portal-usuario-api`, #440 a #460). Escolher uma issue:

1. leva à tela onde aquela proposta aparece, já com o filtro que a evidencia;
2. destaca na tela os elementos daquela proposta, com o número da issue na etiqueta;
3. abre uma faixa roxa com o título da issue, o link para o GitLab e "Limpar destaque".

Serve para apresentar a proposta item a item, e para quem abrir uma issue entender na tela o que ela
propõe. Trocar de tela pelo menu limpa o destaque.

**Como ligar um elemento a uma issue:** `data-issue="440"` no elemento (vários números separados por
espaço, quando o mesmo componente atende a mais de uma issue). A lista das issues está na constante
`ISSUES`, no fim do arquivo, com a tela de destino de cada uma. Conferido: as 21 encontram pelo menos
um elemento na tela para onde levam.

## 8. Publicar

Projeto próprio no Cloudflare Pages, com **nome não adivinhável** (os dois links antigos foram
excluídos em 26/11). O nome do projeto é o endereço, então o sufixo aleatório é o que mantém a URL
difícil de encontrar:

```powershell
cd $env:TEMP; npx --yes wrangler pages project create pdm-oficina-a2049308 --production-branch=production
cd $env:TEMP; npx --yes wrangler pages deploy "C:\dev\prototipo-pdm\deploy-renapem" --project-name=pdm-oficina-a2049308 --branch=production
```

Endereço: **https://pdm-oficina-a2049308.pages.dev**

O `_headers` da pasta traz `X-Robots-Tag: noindex, nofollow, noarchive`, então o link não entra em
buscador. Mas **URL difícil não é controle de acesso**: quem recebe o endereço entra e pode repassar.
Para restringir de verdade, o caminho é o Cloudflare Access, com login por código de e-mail — passo a
passo na seção 11 do `LEIA-ME.md`.

Conferir depois de publicar:

```powershell
(Invoke-WebRequest -UseBasicParsing "https://pdm-oficina-a2049308.pages.dev").Content -match "Vers.o RENAPEM" | Out-Null; $Matches[0]
```
