# Contexto do projeto Planner 2027

Documento para continuar o desenvolvimento em outra conta do Claude. Envie este arquivo junto com o `index.html` e diga: "Este é o meu Planner 2027, leia o CONTEXTO.md e continue a partir dele."

## Objetivo

Aplicativo em formato de agenda planejadora ("um caderno") para uso diário em 2027: planejamento financeiro, implementação de hábitos, tarefas e compromissos semanais. Cada informação em blocos claramente separados, sem nada misturado.

## Estrutura (ordem do caderno)

Abas laterais como divisórias; duas páginas abertas por vez (spread); botões de anterior e próxima.

1. **Início**
   - Capa ("este caderno pertence a") e Índice com botões de backup.
   - Objetivos para este ano: 4 quadrantes (qualidade de vida, pessoal, relacionamento, profissional) + palavra do ano, financeiro, estudos, hábitos a construir.
   - Calendário anual com feriados nacionais + datas importantes por mês.
2. **Finanças (anual)**
   - Base do orçamento: receitas padrão (salário, vale) e categorias (fixo/variável, planejado padrão). Contas e cartões.
   - Grande meta (baseada na aba "preparo" da planilha pessoal): nome, valor necessário, já guardado, meses até a meta; renda prevista, gastos fixos, gastos variáveis que quer manter, valor final. Divisão a dois (pessoa 1, pessoa 2, juntos) com custos da casa, % da renda e sobra de cada um.
   - Faturas: projeção por cartão por mês + crédito lançado no mês anterior (baseada na aba "faturas"). Cofrinhos (metas de investimento) com progresso.
   - Balanço do ano.
3. **Cada mês** (jan a dez 2027; o mês de teste Dez 2026 foi removido)
   - Abertura: calendário mensal editável, foco, prioridades, compromissos, links das semanas.
   - Finanças do mês: resumo (receitas, gasto real, saldo, vale restante), receitas, valor em conta, fatura a pagar. Planejado x real (fixos e variáveis).
   - Lançamentos: formulário (data, descrição, categoria, tipo débito/crédito/vale, valor) e lista. Crédito do mês, vale, aportes nos cofrinhos, saldo após aportes.
   - Semanas (segunda a domingo, mês definido pela quinta-feira): página esquerda com os dias (sábado e domingo lado a lado); página direita com prioridades, notas, hábitos da semana e gastos da semana.
   - Hábitos e revisão: espiral do mês com 5 hábitos (mesmos dados da aba Hábitos anuais e das semanas) e revisão (nota do mês, o que funcionou, o que ajustar, financeiro, gratidão).
4. **Hábitos anuais** (aba depois de dezembro): a espiral de cada mês, 5 hábitos em anéis, cores pastel (rosa, azul, amarelo, verde, roxo).
   - Cada hábito tem nome, meta, unidade e período (semana ou mês). Unidade "dias": marca com um toque. Outras unidades (km, páginas...): o dia pede a quantidade.
   - Meta do mês = meta semanal x 4 (ex: 15 km/semana = 60 km/mês). Sem meta em "dias", a meta do mês é o número de dias do mês.
   - Progresso do mês = soma das quantidades dos dias do mês. Chips por semana mostram a soma da semana contra a meta semanal.
   - Na página da semana, a tabela de hábitos tem bolinhas (dias) ou campos de quantidade, e a coluna Total da semana.
5. **Notas**.
6. **Arquivo 2027** (aba depois de Notas): duas páginas duplas, Livros e filmes / Séries e músicas. Cada item é um cartão com imagem (reduzida no navegador para no máximo 400x600 px, JPEG), Título, Criador (autor, direção, criador, artista), Nota (texto, ex: 2,5) e Anotações (área que se estica). Os nomes dos campos aparecem como texto cinza e somem ao digitar. Itens mais novos primeiro.

## Regras de cálculo

- Débito: entra no gasto real do mês, na categoria.
- Crédito: entra na fatura do mês seguinte.
- Vale: desconta do saldo do vale.
- Aporte: sai do saldo e soma no cofrinho.
- Saldo = salário + bonificação + sobra do mês anterior + extras − débitos. Saldo final = saldo − aportes, e vira a sobra do mês seguinte.
- Planejado da categoria "Fatura" = total projetado da fatura do mês.
- Nomes de hábitos passam automaticamente para o mês seguinte.
- O mês de teste (Dez 2026) foi removido; seus dados são apagados ao abrir o planner.

## Visual

- Estilo retrô anos 70, jovial e descolado (o estilo floral anterior foi descartado por parecer "devocional").
- Fundo: `fundo2.jpg` (padrão geométrico rosa, creme e caramelo).
- Cores: creme `#fffaf5`, tinta cacau `#3b2a28`, rosa `#f3c6c2` e `#e8959b`, caramelo `#b98a52`, linhas `#f1dfd8`.
- Fontes: **Fraunces** (títulos, números dos dias, valores em destaque) e **IBM Plex Serif Light 300** (todo o resto). Ambas do Google Fonts.
- Caderno com contorno escuro e sombra deslocada, abas e botões em pílula, sem grifo rosa nos títulos.

## Tecnologia

- Um único `index.html` (HTML, CSS e JavaScript puro), sem build.
- Dados salvos no `localStorage` e sincronizados com Firebase Firestore (login Google), em `users/{uid}/planner/{doc}`: `core`, `f0` a `f15` (campos divididos por hash da chave) e `led-AAAA-MM` (lançamentos por mês). Cada documento guarda `{json, t}`; vence o mais recente.
- Arquivo 2027: cada item é um documento em `users/{uid}/arquivo/{id}` com `{id, cat, t, c, n, a, img, cr, ts}` (img em data URL). Cache local em IndexedDB (banco `planner2027`, store `arq`). Só carrega ao abrir a página do arquivo. Exclusões ficam marcadas em `S.f['xa-'+id]`.
- Backup em JSON (exportar e importar) na página Índice, incluindo o arquivo com as imagens.

## Preferências da usuária

- Direta, sem narrar etapas; mudanças pontuais em vez de reescrever tudo.
- Nunca usar travessão nem emojis nos textos.

## Próxima alteração combinada (aguardando as imagens)

Visual por estação do ano (hemisfério sul), aplicado ao planner inteiro conforme a data de hoje, conferida ao abrir:
- 4 fundos escolhidos pela Pietra, com os nomes `verao`, `outono`, `inverno` e `primavera`. O visual atual (rosa e caramelo) deixa de existir.
- Cada estação tem a própria imagem de fundo e a própria paleta (papel, tinta, destaques, abas, botões). Estrutura e fontes não mudam.
- Datas de início a confirmar antes de programar: verão 21/12/2026, outono 20/03/2027, inverno 21/06/2027, primavera 23/09/2027, verão 21/12/2027.
- Baixar só a imagem da estação atual.
