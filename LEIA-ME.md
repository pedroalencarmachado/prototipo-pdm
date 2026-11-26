# Protótipo "Janelas de Processamento" — Portal do Pé-de-Meia

> **Handoff completo.** Tudo que foi feito, onde está, como publicar e o que ficou pendente.
> Última atualização: 20/10/2026 · Revisão 5 do protótipo (termos A/B em toda a interface) · roteiro com o manual de conduta (versões A e B, ajustes de 20/10/2026).

---

## Começando em outro computador

Se você acabou de descompactar este pacote num PC novo, faça só isto:

1. **Descompacte em uma pasta simples**, por exemplo `C:\pdm-janelas\`. Evite caminho com acento.
2. **Abra o Claude Code nessa pasta** e diga: *"leia o LEIA-ME.md — vamos continuar o protótipo do Pé-de-Meia"*.
3. **Confirme que há Node instalado** (necessário só para publicar):
   ```powershell
   node --version
   ```
   Se não houver, instale de [nodejs.org](https://nodejs.org) — a versão LTS serve.
4. **Faça o login do Cloudflare** (o token é por máquina, então precisa ser refeito):
   ```powershell
   npx --yes wrangler login
   ```

Só isso. Os dois scripts usam caminho relativo à própria pasta, então funcionam de onde estiverem.
O Chrome só é necessário se você for regerar o PDF do roteiro.

**Nada mais precisa ser configurado.** Não há dependência de OneDrive, de memória do Claude ou de
qualquer estado da máquina anterior — este pacote se basta.

### Repositório no GitHub

Desde 19/10/2026 o pacote vive em **`pedroalencarmachado/prototipo-pdm`**, que passa a ser a cópia
válida (no lugar da pasta do OneDrive). Para continuar de qualquer lugar — inclusive numa sessão do
Claude Code na nuvem — basta abrir o repositório; o `CLAUDE.md` da raiz manda ler este documento.

- **Fora do Windows**, use `node gerar-pacote.mjs` no lugar do `.\gerar-pacote.ps1`. Os dois geram o
  mesmo `deploy/index.html`, byte a byte.
- O `.gitattributes` desliga a conversão de quebras de linha: as fontes são CRLF e precisam continuar
  assim para o `index.html` sair idêntico.
- O `prototipo-cloudflare.zip` não é versionado (é derivado de `deploy/`); os scripts o recriam.
- **Publicar continua sendo pela sua máquina** (seção 6). A sessão na nuvem não tem login do Cloudflare
  e a rede dela não alcança `*.pages.dev`.

---

## Índice

1. [O que é isto](#1-o-que-é-isto)
2. [Links rápidos](#2-links-rápidos)
3. [O problema que a proposta resolve](#3-o-problema-que-a-proposta-resolve)
4. [Vocabulário — o que usar e o que não usar](#4-vocabulário--o-que-usar-e-o-que-não-usar)
5. [Inventário de arquivos](#5-inventário-de-arquivos)
6. [Publicar uma nova versão](#6-publicar-uma-nova-versão)
7. [Regerar o pacote depois de editar o protótipo](#7-regerar-o-pacote-depois-de-editar-o-protótipo)
8. [Regerar o PDF do roteiro](#8-regerar-o-pdf-do-roteiro)
9. [Histórico de revisões](#9-histórico-de-revisões)
10. [Dados do protótipo e gabaritos das 15 tarefas](#10-dados-do-protótipo-e-gabaritos-das-15-tarefas)
11. [Restringir o acesso por e-mail](#11-restringir-o-acesso-por-e-mail)
12. [Pendências](#12-pendências)
13. [Armadilhas do ambiente](#13-armadilhas-do-ambiente)

---

## 1. O que é isto

Protótipo navegável de uma **proposta de evolução do Portal do Usuário do Programa Pé-de-Meia**:
acrescentar a leitura por **janela de processamento** — ver o que foi processado em cada data — ao
lado da leitura que já existe hoje, que é por **ciclo** (ano-referência do dado).

O protótipo é um **arquivo HTML único, sem backend**, com dados ilustrativos. Serve para duas coisas:

- apresentar a proposta ao time do MEC (Laís e Guilherme);
- rodar **testes de usabilidade com operadores de redes federais, estaduais e municipais**, usando o roteiro de 15 tarefas.

Nada nele altera sistema algum. A faixa preta no topo diz, de forma permanente,
*"Protótipo · dados ilustrativos · não é o portal oficial"*.

---

## 2. Links rápidos

| O quê | Onde |
|---|---|
| **Protótipo no ar** (link público, usado nas entrevistas) | https://prototipo-portalpdm.pages.dev |
| Protótipo já na versão A do roteiro (menu "Processamentos") | https://prototipo-portalpdm.pages.dev/?roteiro=a |
| Protótipo já na versão B do roteiro (menu "Janelas de Processamento") | https://prototipo-portalpdm.pages.dev/?roteiro=b |
| Protótipo — artifact (fonte editável no Claude) | https://claude.ai/artifact/5r7JJphRYHVbRn4fu6HX9y |
| Roteiro das entrevistas (com o manual de conduta) — artifact ⚠️ *anterior aos ajustes de 20/10/2026* | https://claude.ai/artifact/4aQCJZZ26h5ksv4TgUT1i6 |
| Documento explicativo da proposta — artifact ⚠️ *desatualizado (revisão 1)* | https://claude.ai/code/artifact/ca5c86ce-3ea5-4e63-ba3d-887a6dfeee7d |
| Painel do Cloudflare | https://dash.cloudflare.com → **Compute → Workers & Pages** → `prototipo-portalpdm` |

**Conta Cloudflare:** `pedro.machado@nees.ufal.br` · subdomínio `pedro-machado.workers.dev` · plano gratuito.

O link público **não é indexado** por buscadores (cabeçalho `x-robots-tag: noindex, nofollow, noarchive`),
mas **hoje qualquer pessoa com o endereço acessa**. Para restringir por e-mail, ver a [seção 11](#11-restringir-o-acesso-por-e-mail).

---

## 3. O problema que a proposta resolve

O Portal responde bem a *"como está o ciclo de 2026"*. Não responde a *"o que aconteceu no
processamento de 26 de agosto"*.

Num mesmo processamento são gerados resultados de **ciclos diferentes**. O caso real que originou tudo:
em agosto de 2026 houve um processamento que atingiu os ciclos de 2024, 2025 e 2026 ao mesmo tempo —
inclusive liberando **pagamento de matrícula do ciclo de 2024**. Um gestor que abre o Portal no dia
seguinte com o ciclo 2026 selecionado vê apenas um terço disso. Para achar o resto precisaria já saber
que havia algo para procurar.

A causa de fundo é o termo **Competência**: nas telas de elegibilidade ele exibe um *contador de
execuções* (por isso o ciclo 2024 chega a `202422` — a 22ª vez que o algoritmo rodou sobre 2024),
enquanto nas telas de pagamento exibe o *marco do calendário* (sempre 01 a 12). Mesmo rótulo, dados
diferentes.

**A proposta:** uma entrada nova no menu (*Processamentos*) com duas telas, e um filtro de janela nas
três listagens que já existem. Nada é removido, nada é reagrupado.

---

## 4. Vocabulário — o que usar e o que não usar

Decidido com o MEC ao longo de duas rodadas de revisão. **Seguir isso em qualquer evolução:**

| Não usar | Usar |
|---|---|
| execuções, apurações, avaliações | **matrículas processadas** |
| reprocessamento | **ciclos afetados** (o conceito sumiu da interface) |
| identificador de apuração (`202608`, `202422`) | nada — foi removido da tela |
| competência / códigos `AAAAMM` | nada na interface; só **incentivo** (Matrícula, Frequência, Conclusão, Enem) |
| elegibilidade (nos cartões de resumo) | **matrículas** |
| EMR e EJA separados na visão de janela | ~~visão única~~ — **desde a Revisão 6:** aba **Visão geral** (EMR + EJA) em todas as telas, com EMR e EJA ao lado |
| data do processamento com dia (`26/08/2026`) | **mês e ano** (`agosto/2026`) — desde a Revisão 6 |

O filtro de **Competência saiu** das listagens. Ficaram **Janela de processamento (filtro pai)** e
**Ciclo (filho)**, dependentes nos dois sentidos: escolher um ciclo reduz as janelas oferecidas,
escolher uma janela reduz os ciclos.

---

## 5. Inventário de arquivos

Tudo abaixo está nesta pasta de handoff. Os caminhos "no projeto" são onde os arquivos vivem
normalmente — a pasta `Documentos\IA\` sincroniza entre seus PCs pelo OneDrive.

### `deploy/` — o que sobe para o Cloudflare

| Arquivo | Para que serve |
|---|---|
| `index.html` | O protótipo inteiro, autocontido (~96 KB). **Precisa se chamar `index.html`** — é o único nome que o Cloudflare serve na raiz do domínio. |
| `_headers` | Aplica `X-Robots-Tag: noindex, nofollow, noarchive` e `Referrer-Policy: no-referrer` em todas as rotas. |
| `_redirects` | Faz qualquer caminho digitado errado cair no protótipo, em vez de um 404. |

No projeto: `Documentos\IA\prototipo-cloudflare\`

### `fontes/` — os arquivos que você edita

| Arquivo | Para que serve |
|---|---|
| `janelas-de-processamento.html` | **Fonte do protótipo.** É o arquivo publicado como artifact no Claude. Não tem `<head>` nem `<!doctype>` — o Claude injeta isso ao publicar. Para virar `index.html` precisa passar pelo script da [seção 7](#7-regerar-o-pacote-depois-de-editar-o-protótipo). |
| `entrevistas-com-as-redes.html` | **Fonte do roteiro** das entrevistas, com o manual de conduta do entrevistador. Também é fragmento. Traz as versões A e B do termo (botões no topo da página) e o CSS de impressão (`@media print`), de onde saem os PDFs. |

> O antigo `entrevistas-print.html` saiu em 20/10/2026: o CSS de impressão foi para dentro da fonte e o
> script de PDF monta a cópia de impressão sozinho. Não há mais dois arquivos para manter iguais.

No projeto: estavam no diretório temporário da sessão; **a cópia válida agora é esta pasta**.

### `entregaveis/`

| Arquivo | O que é |
|---|---|
| `Pe-de-Meia-Entrevistas-com-as-Redes-versao-A-processamento.pdf` | Roteiro com o manual de conduta, versão A (termo "processamento"). 12 páginas A4: manual de conduta, abertura e um bloco de tarefas por página. É o que o moderador usa na sessão das redes A. |
| `Pe-de-Meia-Entrevistas-com-as-Redes-versao-B-janela-de-processamento.pdf` | O mesmo, versão B (termo "janela de processamento"), para as redes B. |
| `Pe-de-Meia-Entrevistas-com-as-Redes-rodada-1.pdf` | Versão anterior do roteiro (7 páginas). Guardado para referência. |
| `Pe-de-Meia-Janelas-de-Processamento-prototipo.pdf` | Deck com as 10 telas comentadas. ⚠️ **É da revisão 1** — mostra reprocessamento, frequência na janela e filtro de competência, tudo já removido. Decisão de 30/09: deixar como está por ora. |

### Scripts

| Arquivo | O que faz |
|---|---|
| `gerar-pacote.ps1` | Lê `fontes/janelas-de-processamento.html`, monta o `deploy/index.html` completo e refaz o zip. |
| `gerar-pacote.mjs` | O mesmo que o `gerar-pacote.ps1`, em Node, para qualquer SO. |
| `gerar-pdf-roteiro.ps1` | Gera os dois PDFs do roteiro (versões A e B) a partir de `fontes/entrevistas-com-as-redes.html`, via Chrome headless. |
| `gerar-pdf-roteiro.mjs` | O mesmo, em Node, para qualquer SO (usa Chrome, Chromium ou Edge; aceita o caminho na variável `CHROME`). |

---

## 6. Publicar uma nova versão

**Não use o painel do Cloudflare para subir arquivo.** Nessa máquina o upload do navegador não
conclui: o arquivo maior fica com um círculo girando para sempre e o campo do nome do app mostra um X
vermelho. São chamadas à API do Cloudflare sendo bloqueadas no navegador — provavelmente uma extensão
ou o proxy da rede. Nenhum projeto chega a ser criado.

**O caminho que funciona** é a linha de comando, publicando uma pasta local com os três arquivos
(`index.html`, `_headers`, `_redirects`). Hoje essa pasta fica em `Downloads\prototipo-cloudflare`
(no PC antigo era `C:\temp\prototipo-cloudflare`; o comando é o mesmo, só muda o caminho).

```powershell
# 1) Descompactar o pacote (prototipo-cloudflare.zip, baixado em Downloads) na pasta de publicação
Expand-Archive "$env:USERPROFILE\Downloads\prototipo-cloudflare.zip" -DestinationPath "$env:USERPROFILE\Downloads\prototipo-cloudflare" -Force

# 2) Conferir a revisão antes de publicar
Select-String -Path "$env:USERPROFILE\Downloads\prototipo-cloudflare\index.html" -Pattern "Revis.o \d+" | ForEach-Object { $_.Matches[0].Value }

# 3) Publicar
npx --yes wrangler pages deploy "$env:USERPROFILE\Downloads\prototipo-cloudflare" --project-name=prototipo-portalpdm
```

**No Mac** (Terminal/zsh; os comandos acima são só do PowerShell do Windows):

```bash
# 1) Descompactar (o Safari às vezes já descompacta sozinho; se a pasta já existir, pule)
unzip -o ~/Downloads/prototipo-cloudflare.zip -d ~/Downloads/prototipo-cloudflare

# 2) Conferir: tem que listar index.html, _headers e _redirects, e mostrar a revisão esperada
ls ~/Downloads/prototipo-cloudflare
grep -o "Revis.o [0-9]*" ~/Downloads/prototipo-cloudflare/index.html | head -1

# 3) Publicar
npx --yes wrangler pages deploy ~/Downloads/prototipo-cloudflare --project-name=prototipo-portalpdm
```

O zip é o `prototipo-cloudflare.zip` que os scripts `gerar-pacote` montam a partir da pasta `deploy/`
(ele não é versionado; peça ao Claude para gerar e enviar, ou rode o `gerar-pacote`). Para uma revisão
nova, também basta trocar só o `index.html` da pasta pelo `deploy/index.html` deste repositório: o
`_headers` e o `_redirects` não mudam desde 30/09.

> **Se um dia publicar direto de um clone deste repositório**, rode o comando de fora da pasta git
> (por exemplo, `cd $env:TEMP` antes). Dentro de uma pasta git, o wrangler usa o nome da branch e
> publica como pré-visualização, sem atualizar a URL principal (seção 13). A pasta `C:\temp\...` não
> tem esse problema.

O `--yes` é obrigatório: sem ele o npx faz a pergunta *"Ok to proceed?"* e qualquer caractere extra
derruba com `npm error canceled`.

Como o nome do projeto é sempre o mesmo, **a URL não muda** — `prototipo-portalpdm.pages.dev` passa a
servir a versão nova em alguns segundos.

### Se pedir login

```powershell
npx --yes wrangler login
```

Abre o navegador pedindo autorização da conta. Autorize e volte ao terminal. O token fica salvo por
algumas semanas.

### Se der erro de leitura dos arquivos

O OneDrive às vezes mantém arquivos como "somente na nuvem" e isso atrapalha a leitura. Nesse caso,
copie para um caminho local e publique de lá:

```powershell
New-Item -ItemType Directory -Force "C:\temp\prototipo-cloudflare" | Out-Null
Copy-Item "$env:USERPROFILE\OneDrive - DB1 Group\Documentos\IA\prototipo-cloudflare\*" "C:\temp\prototipo-cloudflare\" -Force
npx --yes wrangler pages deploy "C:\temp\prototipo-cloudflare" --project-name=prototipo-portalpdm
```

### Conferir que subiu

Abra a URL e olhe o rodapé — deve dizer a revisão esperada. Ou, pelo terminal:

```powershell
(Invoke-WebRequest "https://prototipo-portalpdm.pages.dev").Content -match "Revis.o \d+" | Out-Null; $Matches[0]
```

Para checar os cabeçalhos de não indexação:

```powershell
(Invoke-WebRequest -Method Head "https://prototipo-portalpdm.pages.dev").Headers["x-robots-tag"]
```

### Versões anteriores

Cada publicação ganha também um endereço imutável próprio, no formato
`https://<hash>.prototipo-portalpdm.pages.dev`. Dá para vê-los em **Compute → Workers & Pages →
prototipo-portalpdm → Deployments**. Útil para registrar **qual versão cada entrevistado viu**.

---

## 7. Regerar o pacote depois de editar o protótipo

O arquivo que você edita (`fontes/janelas-de-processamento.html`) **não é** o que sobe. Ele é um
fragmento: começa direto no `<title>` e no `<style>`, sem `<!doctype>`, `<html>` ou `<head>` — porque
o Claude injeta essa estrutura quando publica o artifact. Para o arquivo funcionar sozinho num
servidor, essa estrutura precisa ser montada.

É o que o script faz. Da pasta de handoff:

```powershell
.\gerar-pacote.ps1
```

Fora do Windows (Linux, macOS, sessão na nuvem), o equivalente é `node gerar-pacote.mjs`.

Ele lê a fonte, monta o `deploy/index.html` com `<head>` completo (charset UTF-8, viewport e a meta de
`noindex`) e refaz o `prototipo-cloudflare.zip`. Depois é só rodar o comando da [seção 6](#6-publicar-uma-nova-versão).

> **Se pular essa etapa e subir a fonte direto:** a página carrega, mas todos os acentos aparecem
> quebrados (`MatrÃ­culas`), porque sem o `<meta charset>` o navegador assume latin-1.

---

## 8. Regerar o PDF do roteiro

```powershell
.\gerar-pdf-roteiro.ps1
```

Fora do Windows: `node gerar-pdf-roteiro.mjs`.

Usa o Chrome em modo headless para imprimir `fontes/entrevistas-com-as-redes.html` duas vezes, uma por
versão do termo (`#versao-a` e `#versao-b` no endereço). Resultado: dois PDFs de 12 páginas A4, texto
vetorial (selecionável), cores preservadas, um bloco de tarefas por página, com a versão escrita no
topo de cada página de tarefas.

O CSS de impressão fica **dentro** da própria fonte, no segundo bloco `<style>` (`@media print`). Ele
evita cartões partidos entre páginas, abre uma página nova para a seção 1 e para cada bloco de
tarefas, e compacta o espaçamento. Editou o roteiro? É só rodar o script de novo e conferir se cada
bloco de tarefas continua cabendo numa página.

**Como as versões funcionam na fonte:** cada trecho que muda é um par
`<span class="termo"><span class="va">…processamento…</span><span class="vb">…janela de processamento…</span></span>`.
O `.termo` só dá o destaque na tela (some no papel). Para uma frase nova que cite o termo, use o mesmo
par, ajustando artigo e concordância nos dois lados ("nesse processamento" / "nessa janela de
processamento").

---

## 9. Histórico de revisões

### Revisão 1 — 05/09/2026
Primeira versão da proposta: lista de janelas, detalhe da janela, comparação, e o filtro de janela nas
três listagens. Junto saíram o documento explicativo e o PDF das 10 telas.

### Revisão 2 — 30/09/2026 (após 2 reuniões com o MEC)
Oito pedidos, todos aplicados:

1. Tags de reprocessamento removidas da lista — ficou só "ciclos afetados".
2. "Elegibilidade" virou "matrículas" nos cartões; EMR e EJA agrupados na visão sintética.
3. Identificadores de apuração (`202608`, `202422`) removidos do detalhe da janela.
4. Bloco de frequência retirado do detalhe da janela.
5. Gráfico de pagamento passou a mostrar **valor por ciclo**, não por situação.
6. Visão de janela unificada, sem recorte EMR/EJA.
7. Um termo único para volume processado ("matrículas processadas").
8. Filtro de competência substituído por **janela (pai) + ciclo (filho)**, dependentes.

Nessa rodada entrou a segunda chave de destaque no topo ("destacar o que foi alterado pós revisão",
em teal) e o roteiro de 15 tarefas foi criado.

### Revisão 3 — 06/10/2026 (ajustes pré-piloto)

**No protótipo:**

- **Integridade dos números.** As matrículas processadas numa janela agora batem com "Matrículas na
  Rede": cada ciclo processa o total da rede daquele ciclo. A janela de agosto marca **1.319.109**
  (445.793 + 442.108 + 431.208) — era 1.427.011, que somava EJA e não fechava com o cartão.
- **Elegibilidade filtrada por janela** passou a mostrar *todas* as matrículas processadas, na mesma
  tabela de sempre. Saíram as colunas "situação anterior" e "alterada em" — a janela só restringe
  quais linhas aparecem. O botão na tela da janela virou *"Ver todas as matrículas desta janela"*.
  O antes-e-depois continua no bloco dentro da janela.
- **Comparar janelas** ganhou todas as janelas nos dois seletores, com trava: escolhida a Janela A,
  a B só oferece janelas posteriores. A coluna virou "Variação", lendo de A para B.
- **Gráfico × listagem no Pagamento.** O gráfico dizia 56.074 aguardando e a lista mostrava 3. Gerei
  uma amostra sintética (60 estudantes, ~130 parcelas) e as listagens passaram a **paginar**: mostram
  25 linhas e informam *"Exibindo 25 de 56.074 registros"* — o mesmo número do gráfico.
- **Cores da frequência:** ≥80% verde · 75–80% amarelo · <75% vermelho. Filtro renomeado para
  **"Frequência acumulada"**.
- **Competência removida da interface** (pedido em 06/10, em três etapas): do grupo "Parcelas desta
  janela" na tela de Pagamento, do subtexto da coluna Incentivo na listagem, do grupo "Parcelas
  liberadas" no detalhe da janela, e do modal do estudante.

**No roteiro:**

- Duração para **1 hora**; perfil só **rede estadual** (não existe municipal).
- **3 minutos de navegação livre** no início, com o participante falando em voz alta e o moderador
  apenas anotando, sem responder perguntas.
- "Concluiu" virou três opções: *Sim com facilidade · Sim com dificuldade · Não*.
- Nova medida **Utilidade (1 a 5)** — *"o quão útil essa informação é para o seu dia a dia como
  operador?"* — aplicada nas tarefas **5, 9, 10, 12 e 14**, com a pergunta impressa no pé do cartão.
- Tarefa 4 pede **quantidade de parcelas** e a 6 pede **valor em reais**, de propósito: o gabarito
  manda registrar "não concluiu" se a pessoa trocar a métrica.
- Tarefa 3 passou a perguntar por **ciclo**; a 7 fala em "elegibilidade alterada"; a 10 explicita o
  **Ensino Médio Regular** e pergunta "que tipo de incentivo foi pago"; a 11 pede os estudantes com
  situação "Aguardando Pagamento"; a 12 ganhou duas perguntas extras (sobreposição com o *Consulta
  Estudante* e uso do campo NIS).
- Fechamento reduzido a 3 perguntas. Amostra: **4 participantes**.

### Roteiro da 2ª rodada — 20/10/2026 (após a 1ª rodada de testes)

O protótipo não mudou (segue na revisão 3). Mudou só o roteiro:

1. **Saiu a pergunta sobre o Consulta Estudante** do fim da tarefa 12. Ficou a de uso do campo NIS.
2. **Manual de conduta do entrevistador incorporado** (proposta "Manual do Entrevistador — Conduta nas
   entrevistas com as redes", de 15/10): princípios de conduta, quadro sobre a confusão com o SGP,
   abertura em quatro momentos (apresentação, conversa inicial, explicação da dinâmica, navegação
   livre), regras durante as tarefas e encerramento. Ajustes de forma: a numeração repetida (2.3) virou
   2.3 e 2.4, o "5. Encerramento" virou 4, e o parágrafo "Como usar este manual" foi adaptado, já que
   agora manual e tarefas estão no mesmo documento (e sem a expressão "Módulo Pé-de-Meia no SGP": o SGP
   é outro sistema). O "nome de aba" do princípio "Fidelidade à versão do roteiro da rede" chegou a
   sair e voltou na revisão 4, quando o menu passou a mudar entre as versões.
3. **Conversa inicial ganhou a pergunta 4**, sobre o nome que o operador dá ao sistema (há quem confunda
   o Portal do Usuário com o SGP, e a própria equipe o chama de "Portal do Pé-de-Meia"). Ela reconhece
   que cada rede usa um nome, para não induzir, e tem um seguimento: *"E tem algum outro sistema que você
   usa para o Pé-de-Meia? Como você diferencia um do outro?"*.
4. **Versões A e B do termo**, alternadas entre as redes: A diz *processamento*, B diz *janela de
   processamento*. Muda só o texto lido em voz alta (tarefas 2 a 11, 14 e 15 e as perguntas de
   utilidade); a tarefa 1 usa o verbo ("processou") nas duas. Um PDF por versão.
5. **Tarefa 13**: o enunciado passou a pedir os estudantes abaixo de 80% **em todos os ciclos**, e o
   caminho esperado exige **Ciclo = Todos os ciclos** e **Janela de processamento = Todas as janelas**
   (além de limpar a busca). Resposta: **2 estudantes**.
6. **Tarefa 5** ganhou a pergunta de entendimento *"O que você entende quando dizemos que, na janela de
   processamento de agosto de 2026, os ciclos 2024, 2025 e 2026 foram afetados?"*, com o que indica
   entendimento e os sinais de confusão para o moderador.
7. **Perguntas de utilidade específicas por tarefa** (5, 9, 10, 12 e 14), no lugar da pergunta genérica.
   Cada uma é seguida de *"De 1 a 5, que nota você dá?"*, para a nota continuar comparável entre
   participantes.

### Revisão 4 — 20/10/2026 (protótipo para a 2ª rodada)

**No protótipo:**

- **Menu sem o selo "novo".** A aba *Processamentos* ficou igual às demais (Início, Elegibilidade,
  Frequência, Pagamento): sem o selo e sem a cor roxa. Com a chave *Destacar o que é novo* ligada, ela
  aparece contornada como "menu novo", junto com o resto da proposta.
- **Chave "Roteiro A | B"** na faixa preta do topo. **A** mostra o menu como *Processamentos*; **B**, como
  *Janelas*. As trilhas de navegação acompanham. Dá para abrir já na versão certa pelo endereço
  (`?roteiro=a` ou `?roteiro=b`), e o navegador lembra a última escolha. Sem nada, abre em A.
- **"Situação alterada" virou "Situação de elegibilidade alterada"** na tabela *O que foi processado,
  por ciclo*, no detalhe da janela.
- **Saiu a chave "Destacar o que foi alterado pós revisão"**, com as 13 marcações que ela acendia. A faixa
  ficou com duas chaves: *Roteiro A | B* e *Destacar o que é novo*.

**No roteiro:** os caminhos das tarefas 3, 4, 8 e 9 mostram o nome do menu de cada versão; a tarefa 7 usa
o nome novo da coluna; "Antes de começar" manda marcar a mesma versão no protótipo e traz o link de cada
uma; o princípio de fidelidade voltou a citar o "nome de aba"; e a orientação de abertura fala de uma
chave de destaque só.

### Revisão 5 — 20/10/2026 (termos A/B em toda a interface)

A chave *Roteiro A | B* passou a trocar o termo **em todos os lugares** onde ele aparece, não só no menu.
A versão **A** diz *processamento*; a **B** diz *janela de processamento*, sempre com o termo completo.

- **Menu, trilha, título da tela e aba do navegador:** A = *Processamentos*; B = *Janelas de Processamento*.
- **Texto abaixo do título:** "Cada processamento mostra…" / "Cada janela de processamento mostra…".
- **Abas internas:** *Processamentos · Comparar processamentos* / *Janelas de processamento · Comparar
  janelas de processamento*; seletores *Processamento A/B* / *Janela de processamento A/B*.
- **Detalhe:** título *Processamento de 26/08/2026* / *Janela de processamento de 26/08/2026*; situação
  *Concluído* / *Concluída*; grupo *Matrículas com situação alterada neste processamento* / *nesta janela de
  processamento*; botões *Ver todas as matrículas deste processamento*, *← Todos os processamentos* (e os
  equivalentes em B); *Total do processamento*.
- **Filtros de Elegibilidade, Frequência e Pagamento:** rótulo *Processamento* / *Janela de processamento*;
  opção *Todos os processamentos* / *Todas as janelas de processamento*; *Todos os ciclos do processamento* /
  *da janela de processamento*; a barra de contexto e o botão *Ver o processamento completo* / *Ver a janela de
  processamento completa*.
- **Também:** bloco *Último processamento* / *Última janela de processamento* na tela inicial e o texto abaixo
  dele; contagem da lista; textos de exportação; coluna da listagem de Pagamento sem filtro; colunas do modal do
  estudante; rodapé.
- **Ficaram iguais nas duas** os usos genéricos que já existiam: "matrículas processadas", "data do
  processamento", o aviso "a consulta do mês corrente está em processamento" e a situação de pagamento "Em
  Processamento".
- Conferido percorrendo 18 estados de tela em cada versão: nenhum "janela" visível na A, nenhum
  "processamento" solto na B (fora os genéricos acima), números dos gabaritos inalterados, sem erro de JavaScript.

**No roteiro:** os caminhos esperados citam os rótulos de cada versão (tarefas 1, 2, 3, 4, 5, 8, 9, 10, 11, 13
e 14), e a tabela de versões em "Antes de começar" mostra o menu *Janelas de Processamento* na B. Isso também
resolve a pendência "Todas as janelas" × "todos os processamentos": na versão A, a opção agora se chama *Todos
os processamentos*.

### Roteiro — ajustes de 20/10/2026 (reunião com a CGARB)

O protótipo não mudou (segue na revisão 5). Mudou só o roteiro, e os dois PDFs foram regerados:

1. **Perfil:** operadores de redes **federais, estaduais e municipais** (a CGARB pediu passar pelas três). Isso
   substitui o "só rede estadual" da revisão 3.
2. **Rodada:** saiu qualquer referência à rodada (texto de abertura e rodapé), porque o roteiro será reutilizado nas próximas.
3. **Seção 1:** nova **explicação padrão sobre o SGP × Portal do Pé-de-Meia**, em texto para ler em voz alta quando o
   operador confundir os dois (texto-base a confirmar com a equipe, ver seção 12); nova linha para **mais de um
   operador na mesma rede** (um compartilha a tela e é a referência das métricas; os outros comentam livremente).
4. **Seção 2:** a 2.4 virou *Compartilhamento de tela e navegação livre*, com o convite para compartilhar a tela e o
   envio do link já com a versão da rede. Na 2.3, a frase dos números fictícios ganhou o aviso de que o protótipo foi
   montado com a rede estadual da Bahia, com dados fictícios, e uma fala extra só para a rede da Bahia.
5. **Antes do bloco A:** quadro *Como ler os cartões das tarefas*. A resposta esperada é só o que está em **verde e
   negrito**; todo o resto do quadro verde (números de apoio, "não concluiu" etc.) passou a texto comum.
6. **Termo "janela" na versão A:** os textos do moderador que ainda diziam "janela" agora seguem o par A/B (título do
   bloco B, etiquetas das tarefas 5, 11, 13 e 15, respostas das tarefas 2, 8, 9, 11, 14 e 15, caminho da 13 e
   descrições dos blocos C e D).
7. **Tarefa 3:** "…no ciclo de 2026?". **Tarefa 9:** "Descubra em quantos processamentos do ciclo de 2026 o ciclo de
   2024 foi afetado." **Tarefa 11:** a resposta esperada passou a ser **chegar à lista** com Processamento =
   26/08/2026 e Situação = Aguardando Pagamento; o 56.074 virou apoio (isso resolve a pendência antiga do gabarito
   da 11).
8. **Perguntas de utilidade** (tarefas 5, 9, 10, 12 e 14) em dois passos: primeiro *"O quanto você considera útil…?"*,
   resposta livre, e só depois *"De 1 a 5, que nota você dá?"*. Atualizados o quadro "As perguntas de utilidade", a
   regra 3.1 e a linha "Utilidade" da tabela de registro. Na tarefa 9, "foi processado" virou "foi afetado".
9. **Seção 4:** o mediador pode pedir para o operador parar de compartilhar a tela e seguir para o encerramento; ele
   pode manter o protótipo aberto.
10. **Diagramação:** a seção 2 deixou de abrir página própria (o conteúdo novo estouraria o limite). Os PDFs foram de 11
    para 12 páginas.


### Revisão 7 — 16/11/2026 (ajustes do Pedro antes do vídeo demonstrativo)

| # | Ajuste | Como ficou |
|---|---|---|
| 1 | Só a versão B | Saiu a chave *Roteiro A \| B*; o protótipo usa sempre "janela de processamento" (o `?roteiro=` é ignorado) |
| 2 | Agosto × "Todas as janelas" iguais | Testado um bloco "O que aconteceu…" com o acumulado do ciclo; **revertido no mesmo dia** a pedido do Pedro: volta o comportamento da Revisão 6 (com uma janela, a situação logo depois dela; sem janela, a atual). Agosto e "Todas as janelas" coincidem porque agosto é a janela mais recente; o texto ao lado de "Matrículas" agora diz "situação atual — igual à de depois da última janela de processamento, agosto/2026". Os pagamentos já diferiam (acumulado × só a janela) |
| 3 | Frase dos 80% no 👁 | Removida |
| 4, 5 | Motivo da alteração | Só o nome do critério: sem código TCI, sem "Regularizado:" e "Novo critério identificado:" |
| 6 | "nove parcelas do ciclo 2024" | Removido das tabelas de parcelas |
| 7 | Selo "novo" no Comparar | Removido |
| 8 | Calendário operacional | Faixa com o link em todas as telas (Início, Elegibilidade, Frequência, Pagamento, Janelas e detalhe) |
| 9 | Próximas janelas | Quatro cartões numa linha: mês/ano, "Janela aberta"/"Janela fechada", e o período de envio de dados — o envio voltou a pedido do Pedro (16/11); a frequência que a janela recebe não aparece |
| — | Texto do topo de Janelas de Processamento | "Cada janela de processamento mostra…" saiu de baixo do título e foi para um (i) ao lado dele, para ganhar espaço (16/11) |
| — | Mensagem abaixo da tabela do Comparar | Removida (16/11) |
| — | **Ciclo 2024 é ciclo encerrado** | Regra do MEC (17/11): o envio de dados de 2024 encerrou em **out/2025**, então numa janela de 2026 uma matrícula de 2024 **não passa de "Não elegível" para "Elegível"** — só sai de **"Elegibilidade indefinida"** (o estudante ainda pode corrigir o CadÚnico). As 5 matrículas de 2024 alteradas em agosto/2026 passaram a vir de elegibilidade indefinida, com motivos de divergência cadastral (nome, data de nascimento e CPF divergentes do CadÚnico). Para 2025 o prazo vai até out/2026, então as mudanças das janelas de 2026 seguem válidas. Nada disso é dito na tela, a pedido do MEC, para não confundir |
| — | Períodos de envio das próximas janelas | Conferidos com o calendário operacional (MEC, 17/11): setembro 11/08 a 04/09, outubro 08/09 a 02/10, novembro 06/10 a 06/11 e dezembro 10/11 a 04/12 |
| 10 | "a maioria continua com a mesma situação" | Removido |
| 11 | Linhas coloridas dos cartões | Removidas (cartões de matrícula e os demais do mesmo componente) |
| 12 | "apurada em …" | Removido do 👁 e da Frequência (a frequência de um mês pode entrar em mais de uma janela) |

Conferido no navegador, depois da reversão do item 2: 423 telas (5 telas × janela × ciclo × modalidade, "só alteradas", 6 detalhes e o 👁 de todos os
estudantes) sem erro, sem "NaN", sem os textos removidos e sem tabela rolando na horizontal em 1366 px. O roteiro do vídeo
(`entregaveis/roteiro-video-demonstrativo.md`) foi atualizado.

### Revisão 6 — 13/11/2026 (reunião com o MEC sobre as mudanças propostas)

Devolutiva do MEC aplicada ao protótipo das entrevistas. Parte dos ajustes repete o que já tinha sido feito no
Painel de Gestão (`fontes/painel-de-gestao.html`, ver `PAINEL-DE-GESTAO.md`); nem tudo do painel veio para cá —
só os 23 itens abaixo. **O roteiro não foi mexido** e os gabaritos mudaram (ver seção 10).

| # | Ajuste | Como ficou |
|---|---|---|
| 1 | Aviso "Os últimos dados consolidados são de Junho" | Removido do Início |
| 2 | Filtros entre telas | Trocar de tela pelo menu volta ao padrão; atalhos ("Ver…", bloco do processamento, botões das telas) levam o recorte junto (`irCom`). Etiquetas "Filtros em uso", removíveis, e "Limpar filtros" |
| 3 | "Matrículas processadas" e "situação alterada" | (i) explicando no Início; texto explicativo e colunas *passaram a ser elegíveis* / *deixaram de ser elegíveis* no detalhe e no Comparar |
| 4 | Ciclos anteriores | Aviso "também alterou os ciclos anteriores…" com "Por que isso acontece?" (Início e detalhe) e etiqueta "! inclui ciclos anteriores" na lista |
| 5 | Lista de afetados perto do número | "Ver as N alteradas" em cada ciclo do detalhe → Elegibilidade com o filtro "Só com situação alterada neste processamento" e a coluna "Antes" |
| 6 | Motivo da situação | Na Elegibilidade: motivo na linha, filtro "Motivo" e um **(i)** que abre (mouse ou clique) o porquê de estar elegível, indefinida ou não elegível. No 👁: o mesmo (i) na tabela "Situação por ciclo" e o bloco do Portal com os critérios (TCI/status, textos da wiki) |
| 7 | Visão por estudante (EMR + EJA) | Aba **Visão geral** em Início, Elegibilidade, Frequência, Pagamento, Processamentos e detalhe; coluna Modalidade nas listas; no 👁, "Matrículas do estudante" (caso: CPF `468.135.792-46`, EMR 2025 + EJA 2026). Totais de EMR e EJA derivados com pesos fixos (`PART_EMR`) e EMR + EJA = Visão geral |
| 8 | Listas em destaque | Cabeçalho da lista logo abaixo dos cartões, com busca, Município e demais filtros logo embaixo; exportação depois da lista |
| 9 | Exportação | Texto diz que a planilha considera o que está **filtrado e visível na lista**, com o número de registros e o recorte |
| 10 | Comparar em destaque | Aba com ícone e selo "novo", chamada na lista de processamentos, seletores A → B em caixas |
| 11 | Parcela bloqueada | Situação **Bloqueado** com motivo (linha + (i)) na lista de Pagamento e no 👁; filtro de situação; (i) com os motivos no cartão "Bloqueados". 3 parcelas = o cartão do consolidado (motivos ilustrativos em `MOT_BLOQ`) |
| 12 | Só mês e ano | `agosto/2026` em todo lugar que identifica o processamento; saíram Início/Término e "Concluído em …" (ficaram "Processado em" e data de pagamento da parcela, que são da parcela) |
| 13 | Calendário operacional | Faixa com (i) e link "Consultar o calendário operacional ↗" na tela de Processamentos (não abre nada) |
| 14 | Calendário de processamentos | Aberto (verde) e próximos (cinza) acima dos concluídos, **sem** ciclos afetados e sem observações |
| 15 | Faixa no topo do Início | O bloco do processamento vem antes dos totais e acompanha o filtro |
| 16 | Consulta Estudante | Removido do Início |
| 17 | Total das listas | "Exibindo 25 de **132.213** registros", com o total em destaque |
| 18 | Gráfico de pagamentos | Mantido; saíram as cores das categorias (a linha colorida de cada cartão). O consolidado passou a mostrar os **Depositados** (96.999) para as situações fecharem com o total, e o total em valor foi recalculado das parcelas (R$ 279.336.000,00) |
| 19, 23 | Números mudam por processamento | Cartões de matrícula, frequência e pagamento do Início e das telas mudam com o processamento e o ciclo. `RETRATO` volta no tempo a partir de `REDE`; a **elegibilidade indefinida cai** a cada processamento (2026: 5.193 → 3.899 → 2.877 → 2.076 → **1.139 em julho** → **66 em agosto**) |
| 20 | Indefinida → elegível | Com um processamento escolhido, a lista mostra a situação **naquele momento** (`sitEm`): em julho, 30195562, 30203317 e 29993866 aparecem como indefinidas; em agosto, elegíveis (e no filtro "só alteradas") |
| 21 | Frequência abaixo e acima de 80% | `890.123.456-78` (28330614) passou para o ciclo 2026: maio 74,1% (apurada em julho, sem parcela) e junho 86,3% (apurada em agosto, parcela paga). A Frequência mostra os meses apurados até o processamento escolhido |
| 22 | Motivo no 👁 | Coluna "Motivo da alteração" na tabela "Situação por ciclo" e no detalhe do processamento |

**Integridade (conferido no navegador em 13/11/2026):** 1.178 telas (2 roteiros × 5 telas × processamento × ciclo ×
modalidade × filtros, 6 detalhes × 3 modalidades, 15 comparações e o 👁 de todos os estudantes) sem erro, sem "NaN", sem
"janela" na versão A (fora o texto oficial "próxima janela de envio de dados" das mensagens do Portal) e sem data com dia
no Início, na Elegibilidade, na Frequência, na lista e no detalhe dos processamentos (fora o período de envio de dados do calendário); cartões de matrícula fecham (rede = elegível + pendência + indefinida + não elegível) e
EMR + EJA = Visão geral em todos os recortes; nenhuma tabela rola na horizontal em 1366 px.

---

## 10. Dados do protótipo e gabaritos das 15 tarefas

Todos os números abaixo foram **conferidos rodando contra a versão publicada**. Se você mexer nos
dados, refaça essa conferência antes de usar o roteiro.

### Números-chave

| Indicador | Valor |
|---|---|
| Matrículas na rede — ciclo 2026 / 2025 / 2024 | 445.793 · 442.108 · 431.208 |
| Matrículas na rede — todos os ciclos | **1.319.109** |
| Janelas existentes | 6, de 25/03/2026 a 26/08/2026 |
| Janela de 26/08/2026 — ciclos afetados | 2024, 2025 e 2026 |
| Janela de 26/08/2026 — processadas | 1.319.109 |
| Janela de 26/08/2026 — parcelas / valor | 227.942 · R$ 50.819.600,00 |
| └ ciclo 2026 (Frequência) | 212.004 · R$ 42.400.800,00 |
| └ ciclo 2025 (Conclusão) | 6.539 · R$ 6.539.000,00 |
| └ ciclo 2024 (Matrícula + Frequência) | 9.399 · R$ 1.879.800,00 |
| Janela de 24/07/2026 — valor | R$ 43.009.200,00 |
| Aguardando pagamento na janela de agosto | 56.074 |

### Gabaritos

> ⚠️ **Revisão 6 (13/11/2026):** o protótipo mudou e alguns gabaritos abaixo deixaram de valer. O roteiro **não** foi
> atualizado. O que muda: **T1** — o processamento aparece como *agosto/2026* (sem dia nem hora); **T13** — a lista
> de frequência traz só os elegíveis e o acumulado dos meses apurados: com todos os ciclos e todos os processamentos,
> "abaixo de 80%" mostra **1** estudante (8142093375) de 77.314; 5712230375 virou não elegível e 6180442379
> (890.123.456-78) passou para o ciclo 2026, acima de 80% no acumulado. Continuam valendo: T2 (1.319.109), T3 (6),
> T4 (227.942), T5, T6 (R$ 1.879.800,00), T7 (3.417), T8 (R$ 7.810.400,00), T9, T10, T11 (56.074 · 1.609 · 52.153),
> T12 e T15. **T14** (26440817): a janela e o ciclo continuam, mas a situação anterior passou de "Não elegível" para **"Elegibilidade indefinida"** (ciclo 2024 é ciclo encerrado — ver a Revisão 7). Na T4 a T11, onde o roteiro diz "26/08/2026", a tela diz "agosto/2026".

| # | Tarefa | Resposta |
|---|---|---|
| 1 | Último processamento | 26/08/2026, concluído às 07:48 |
| 2 | Matrículas processadas nele | 1.319.109 |
| 3 | Processamentos no ciclo de 2026 | 6 |
| 4 | **Quantas parcelas** na janela de agosto | 227.942 |
| 5 | Ciclos afetados | 2024, 2025 e 2026 · *pergunta de entendimento + utilidade* |
| 6 | **Valor** liberado ao ciclo 2024 | R$ 1.879.800,00 |
| 7 | Matrículas do ciclo 2024 com elegibilidade alterada | 3.417, de 431.208 processadas |
| 8 | Comparar julho e agosto | Agosto, R$ 7.810.400,00 a mais |
| 9 | Em quantos processamentos do ciclo de 2026 o ciclo 2024 foi afetado | Um só (26/08/2026) · *perguntar utilidade* |
| 10 | Janela de agosto + ciclo 2025, que incentivo | Conclusão · 6.539 parcelas · R$ 6.539.000,00 · *perguntar utilidade* |
| 11 | Estudantes com pagamento "Aguardando Pagamento" na janela de agosto | **Chegar à lista** com Processamento = 26/08/2026 e Situação = Aguardando Pagamento. O total (56.074) é apoio: só aparece com Ciclo = Todos os ciclos da janela (1.609 no ciclo 2025, 52.153 no 2026) |
| 12 | NIS `20055510001` | Estudante 1000068739 — Elegível, matrícula 30279793, Salvador · *utilidade + pergunta sobre o campo NIS* |
| 13 | Frequência acumulada abaixo de 80%, em todos os ciclos | **2**, com Ciclo = Todos os ciclos e Janela = Todas as janelas: 5712230375 (76,15%, amarelo) e 6180442379 (74,4%, vermelho). Quem chega das tarefas 10–12 ainda está com janela 26/08, ciclo 2025 e o NIS na busca, e vê 0 *(conferido em 20/10/2026)* |
| 14 | Matrícula `26440817` — quando mudou | Janela de 26/08/2026; era Não elegível, ciclo 2024 · *perguntar utilidade* |
| 15 | CPF `123.456.789-01` — quantas parcelas | 2, ambas pagas (Matrícula e Frequência), na janela de 26/08/2026 |

### Como a base funciona

- **17 estudantes nomeados** respondem às buscas por nome, CPF, NIS e matrícula. São eles que
  sustentam os gabaritos — não mexa nos CPFs e NIS sem refazer a conferência.
- **60 estudantes sintéticos** (gerados em tempo de carga, determinísticos) enchem as listagens para
  elas parecerem reais. Têm sempre frequência ≥80% e situação Elegível, justamente para não
  interferir nos gabaritos dos filtros.
- Os **CPFs e NIS são fictícios** e foram verificados para não colidirem entre si — uma colisão
  chegou a quebrar a busca do CPF `123.456.789-01`, que retornava 2 resultados porque batia com o NIS
  de outro estudante.
- **A busca atravessa os ciclos** (acha a pessoa mesmo com o filtro em outro ano, e avisa isso ao lado
  da contagem); os **filtros de lista** respeitam o ciclo selecionado. Essa diferença é uma decisão de
  desenho ainda não validada — está anotada no roteiro para o moderador observar.

---

## 11. Restringir o acesso por e-mail

**Ainda não configurado.** O link está aberto a quem tiver o endereço. O caminho é o Cloudflare
Access, grátis até 50 usuários. Quem abrir vai receber **um código de 6 dígitos por e-mail** — não
precisa ter conta Cloudflare nem Google.

### Parte 1 — Ativar o Zero Trust (uma vez só)

1. No painel, menu lateral, em *Protect & connect* → **Zero Trust**.
2. Clique em **Get started**.
3. Escolha um **nome de equipe** — sugestão `nees-pdm`. Vira o endereço da tela de login:
   `nees-pdm.cloudflareaccess.com`.
4. Escolha o plano **Free**.
5. Se pedir método de pagamento, é esperado mesmo no gratuito — não há cobrança.

### Parte 2 — Confirmar o login por código

6. Zero Trust → **Settings** → **Authentication**.
7. Em *Login methods*, confirme que **One-time PIN** está ativo (costuma vir ligado).

### Parte 3 — Ligar a proteção no projeto

8. Painel principal → **Compute → Workers & Pages** → `prototipo-portalpdm` → **Settings**.
9. Ative **Enable access policy**.

> Isso protege apenas os endereços de pré-visualização. **O link principal ainda fica aberto** — é
> aqui que a maioria para achando que terminou.

### Parte 4 — Estender para o link principal

10. Clique em **Manage** na política criada (leva ao Zero Trust).
11. **Access controls → Applications** → sua aplicação → **Configure**.
12. Na seção **Public hostname**, **apague o `*`** do campo de subdomínio e salve.
13. Se der erro ao salvar, mude o **Application name** (ex.: `Prototipo PDM producao`) e salve de novo
    — a documentação da Cloudflare avisa que esse erro acontece e que renomear resolve.
14. *Opcional:* volte ao projeto e ative o *access policy* mais uma vez para recriar a política dos
    previews, agora separada.

### Parte 5 — Definir quem entra

15. Na aplicação → aba **Policies** → criar/editar política (ex.: `Participantes do piloto`).
16. **Action: Allow**. Em **Include**, combine:
    - **Emails** — lista de e-mails individuais, um por linha;
    - **Emails ending in** — domínio inteiro, ex. `@mec.gov.br`.
17. **Inclua o seu próprio e-mail**, senão você se tranca para fora. O Access é *negar por padrão*.

### Parte 6 — Duração da sessão

18. Ainda na aplicação, ajuste **Session Duration** para **24 horas** ou **1 semana**, para o
    participante não precisar logar de novo no meio da entrevista.

### Parte 7 — Testar

19. Janela anônima → abrir a URL → entrar com um e-mail **da lista** → confirmar que o protótipo abre.
20. Repetir com um e-mail **fora da lista** → tem que bloquear. É esse segundo teste que prova que
    funcionou.

### Observações práticas

- **Cadastre os participantes antes.** Esperar o código chegar durante a sessão queima os primeiros
  minutos, justamente quando você quer medir a primeira impressão da tela.
- **Avise sobre a caixa de spam** — o código vem de um remetente da Cloudflare e e-mail institucional
  de órgão público costuma filtrar.
- **Para destravar rápido**, se algo der errado na hora: projeto → **Settings** → desativar o
  *access policy*. O link volta a ser aberto na hora.

**Documentação:** [aplicação self-hosted](https://developers.cloudflare.com/cloudflare-one/applications/configure-apps/self-hosted-public-app/)
· [Access no domínio pages.dev](https://developers.cloudflare.com/pages/platform/known-issues/)

### Pausar os links sem excluir o projeto

O Cloudflare Pages **não tem botão de pausar**. Para tirar um link do ar sem perder o projeto, o
endereço nem o histórico de deploys, publique a página de manutenção que está em **`manutencao/`**
(`index.html`, mais o `_headers` com `noindex` e o `_redirects` que manda qualquer rota para ela).
A mesma pasta serve aos dois projetos — muda só o `--project-name`:

```powershell
cd $env:TEMP; npx --yes wrangler pages deploy "C:\dev\prototipo-pdm\manutencao" --project-name=prototipo-portalpdm --branch=production
cd $env:TEMP; npx --yes wrangler pages deploy "C:\dev\prototipo-pdm\manutencao" --project-name=prototipo-portalpdm-gestao --branch=production
```

Para voltar ao normal, republique as pastas de sempre (`deploy/` e `deploy-gestao/`) ou use
**Rollback** no deployment anterior, pelo painel. Os dois projetos são independentes: dá para pausar
só um.

A página diz, com todas as letras, que **o Programa Pé-de-Meia não foi afetado** — quem cair nela por
um link antigo não pode achar que o Portal oficial saiu do ar.

---

## 12. Pendências

| O quê | Situação |
|---|---|
| **Cloudflare Access** | Não configurado. Passo a passo na seção 11; parei na tela de boas-vindas do Zero Trust (botão *Get started*). |
| **Documento explicativo da proposta** | É da revisão 1. Ainda fala de reprocessamento, frequência dentro da janela e filtro de competência. Precisa ser atualizado antes de circular. |
| **PDF das 10 telas** | Também da revisão 1. Decisão de 30/09: deixar como está "a princípio". |
| **Rodadas de teste** | Em 20/10/2026 saiu do roteiro a referência à rodada (dizia 2ª). Conferir se o histórico acima, que fala de uma 1ª rodada já realizada, ainda vale. Ainda vale registrar aqui os achados sobre o protótipo em si. |
| **`gerar-pdf-roteiro.ps1` reescrito sem teste no Windows** | A versão Node foi executada e conferida. A de PowerShell foi reescrita para gerar as duas versões e revisada, mas não rodou num Windows ainda. |
| **PDFs do roteiro sem a tipografia do projeto** | Os PDFs de 20/10/2026 foram gerados numa sessão sem acesso ao Google Fonts, então saíram com a fonte reserva (Inter) no lugar de Public Sans e Raleway. O conteúdo está correto. Para a tipografia original, rode `node gerar-pdf-roteiro.mjs` numa máquina com internet e confira que cada bloco de tarefas continua numa página. |
| **Explicação padrão sobre o SGP** | O texto da seção 1 do roteiro foi redigido só com o que já constava no projeto (o SGP é outro sistema; o Portal é onde se consulta elegibilidade, frequência e pagamento). Falta a equipe confirmar como descrever o SGP aos operadores. |
| **Tarefa 6 do roteiro** | Mantive o recorte do ciclo 2024 ("valor liberado ao ciclo 2024"). Se a intenção era o valor da janela inteira (R$ 50.819.600,00), é uma linha para trocar. |
| **Modal do estudante** | Removi a coluna de competência também ali, indo além do pedido explícito. Se quiser o código de volta no detalhe individual, é só reverter. |
| **Três pontos técnicos nunca validados** | Herdados da apuração de agosto: (a) de qual campo cada tela puxa o filtro; (b) se existe rastreabilidade de pagamento por execução — sem isso a janela não consegue afirmar quais parcelas saíram de qual execução; (c) intervalo das parcelas de frequência, 02–10 ou 02–09. |

---

## 13. Armadilhas do ambiente

Coisas que já custaram tempo e vão se repetir:

- **Upload pelo painel do Cloudflare não funciona** nesta máquina. Sintoma: arquivo maior com spinner
  infinito e X vermelho no campo do nome. Use sempre o `wrangler` pela linha de comando.
- **`npx` sem `--yes`** falha com `npm error canceled` — o prompt de confirmação recebe caractere extra.
- **O menu do Cloudflare mudou:** o antigo "Workers & Pages" agora fica em **Compute → Workers &
  Pages**. A home também tem upload direto no cartão *"Ship something new"*, mas ele esbarra no mesmo
  bloqueio do painel.
- **Pages está em modo de manutenção** (a Cloudflare convergiu para Workers), mas
  `wrangler pages deploy` continua funcionando e entrega a URL `.pages.dev`, mais curta que a de Worker.
- **O arquivo precisa ser `index.html`** na raiz do pacote, senão a URL principal dá 404.
- **Sem `<meta charset>` os acentos quebram** — por isso o `gerar-pacote.ps1` existe.
- **Sem internet, o PDF do roteiro sai com outra fonte.** A fonte do roteiro carrega Public Sans e Raleway do Google
  Fonts. Numa sessão sem acesso a ele (como a da nuvem), o Chrome usa a fonte reserva e a paginação muda. Gere os PDFs
  finais numa máquina com internet.
- **Para gerar PDF** não há `pdftoppm` nem LibreOffice nesta máquina. O caminho que funciona é o
  Chrome headless (`--headless --print-to-pdf`), e para inspecionar o PDF gerado, `pymupdf` via Python.
- **Scripts `.ps1` precisam ser ASCII puro.** O PowerShell 5.1 lê arquivos de script como ANSI, não
  UTF-8: um travessão ou acento no meio de uma string vira `â€”` e quebra o parser antes mesmo de o
  script rodar. Por isso os dois scripts desta pasta não têm acento algum.
- **`wrangler pages deploy` dentro de uma pasta git publica como pré-visualização.** Ele usa o nome da
  branch atual e, se não for a branch de produção do projeto, a URL principal não muda. Rode o comando
  de fora do repositório (`cd $env:TEMP`), como na seção 6.
- **O Chrome escreve a confirmação do PDF no stderr**, e no PowerShell 5.1 isso vira
  `NativeCommandError` — com `$ErrorActionPreference = "Stop"` o script morre mesmo tendo gerado o
  arquivo corretamente. O `gerar-pdf-roteiro.ps1` contorna afrouxando a preferência só naquela
  chamada e validando pela existência do arquivo.

---

## 14. Como este pacote está organizado

```
PDM-Janelas-handoff/
├── LEIA-ME.md                  <- este documento
├── CLAUDE.md                   <- instrucoes curtas para o Claude Code (aponta para cá)
├── gerar-pacote.ps1            <- fonte  ->  deploy/index.html + zip (Windows)
├── gerar-pacote.mjs            <- o mesmo, em Node (qualquer SO)
├── gerar-pdf-roteiro.ps1       <- fonte  ->  PDFs do roteiro, versoes A e B (Windows)
├── gerar-pdf-roteiro.mjs       <- o mesmo, em Node (qualquer SO)
├── prototipo-cloudflare.zip    <- o pacote pronto (gerado, fora do git)
├── deploy/                     <- o que vai para o Cloudflare
│   ├── index.html
│   ├── _headers
│   └── _redirects
├── fontes/                     <- o que você edita
│   ├── janelas-de-processamento.html
│   └── entrevistas-com-as-redes.html
└── entregaveis/
    ├── Pe-de-Meia-Entrevistas-com-as-Redes-versao-A-processamento.pdf
    ├── Pe-de-Meia-Entrevistas-com-as-Redes-versao-B-janela-de-processamento.pdf
    ├── Pe-de-Meia-Entrevistas-com-as-Redes-rodada-1.pdf
    └── Pe-de-Meia-Janelas-de-Processamento-prototipo.pdf
```

**Fluxo normal de trabalho:** editar `fontes/janelas-de-processamento.html` → rodar
`.\gerar-pacote.ps1` → rodar o comando de publicação da [seção 6](#6-publicar-uma-nova-versão) →
conferir o rodapé na URL.

A pasta inteira vive em `Documentos\IA\PDM-Janelas-handoff\`, que sincroniza pelo OneDrive entre os
seus PCs. O `gerar-pacote.ps1` e o `gerar-pacote.mjs` reproduzem o `index.html` publicado byte a
byte. O `gerar-pdf-roteiro.mjs` gera as duas versões do roteiro (12 páginas cada); o
`.ps1` equivalente ainda não foi rodado no Windows (seção 12).
