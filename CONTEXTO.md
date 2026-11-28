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
3. **Cada mês** (Dez 2026 teste + jan a dez 2027)
   - Abertura: calendário mensal editável, foco, prioridades, compromissos, links das semanas.
   - Finanças do mês: resumo (receitas, gasto real, saldo, vale restante), receitas, valor em conta, fatura a pagar. Planejado x real (fixos e variáveis).
   - Lançamentos: formulário (data, descrição, categoria, tipo débito/crédito/vale, valor) e lista. Crédito do mês, vale, aportes nos cofrinhos, saldo após aportes.
   - Semanas (segunda a domingo, mês definido pela quinta-feira): página esquerda com os dias (sábado e domingo lado a lado); página direita com prioridades, notas, hábitos da semana e gastos da semana.
   - Hábitos e revisão: tracker do mês (8 hábitos x dias) e revisão (nota do mês, o que funcionou, o que ajustar, financeiro, gratidão).
4. **Tracker circular**: um por mês, 5 hábitos em anéis, cores pastel (rosa, azul, amarelo, verde, roxo) que aparecem só ao clicar no dia.
5. **Notas**.

## Regras de cálculo

- Débito: entra no gasto real do mês, na categoria.
- Crédito: entra na fatura do mês seguinte.
- Vale: desconta do saldo do vale.
- Aporte: sai do saldo e soma no cofrinho.
- Saldo = salário + bonificação + sobra do mês anterior + extras − débitos. Saldo final = saldo − aportes, e vira a sobra do mês seguinte.
- Planejado da categoria "Fatura" = total projetado da fatura do mês.
- Nomes de hábitos passam automaticamente para o mês seguinte.
- Dezembro 2026 é mês de teste, isolado de 2027 (nada passa para janeiro) e apagado automaticamente em 01/01/2027.

## Visual

- Estilo retrô anos 70, jovial e descolado (o estilo floral anterior foi descartado por parecer "devocional").
- Fundo: `fundo2.jpg` (padrão geométrico rosa, creme e caramelo).
- Cores: creme `#fffaf5`, tinta cacau `#3b2a28`, rosa `#f3c6c2` e `#e8959b`, caramelo `#b98a52`, linhas `#f1dfd8`.
- Fontes: **Fraunces** (títulos, números dos dias, valores em destaque) e **IBM Plex Serif Light 300** (todo o resto). Ambas do Google Fonts.
- Caderno com contorno escuro e sombra deslocada, abas e botões em pílula, sem grifo rosa nos títulos.

## Tecnologia

- Um único `index.html` (HTML, CSS e JavaScript puro), sem build.
- Dados salvos no `localStorage` e sincronizados com Firebase Firestore (login Google), em `users/{uid}/planner/{doc}`: `core`, `f0` a `f15` (campos divididos por hash da chave) e `led-AAAA-MM` (lançamentos por mês). Cada documento guarda `{json, t}`; vence o mais recente.
- Backup em JSON (exportar e importar) na página Índice.

## Preferências da usuária

- Direta, sem narrar etapas; mudanças pontuais em vez de reescrever tudo.
- Nunca usar travessão nem emojis nos textos.
