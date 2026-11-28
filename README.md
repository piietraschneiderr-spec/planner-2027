# Planner 2027

Planner-agenda pessoal em formato de caderno: objetivos do ano, calendário, planejamento mensal e semanal, hábitos e controle financeiro. É uma página web estática (GitHub Pages) que guarda os dados no Firebase, com login pela conta Google. Assim funciona no celular e em qualquer navegador.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O planner inteiro (layout, cálculos e sincronização) |
| `fundo2.jpg` | Imagem de fundo |
| `firebase-config.js` | Configuração do seu projeto Firebase (você preenche) |
| `firestore.rules` | Regras de segurança para colar no Firestore |
| `CONTEXTO.md` | Histórico de decisões do projeto, para continuar editando com o Claude |

Nenhum dado pessoal fica no código. Tudo o que você preenche vai para o seu navegador e para o Firestore da sua conta.

## Passo a passo

Use sempre contas pessoais (e-mail pessoal), nunca as da empresa.

### 1. Criar o projeto no Firebase

1. Acesse https://console.firebase.google.com e entre com sua conta Google pessoal.
2. Clique em **Criar projeto** (ou "Adicionar projeto"), dê um nome (ex: `planner-2027`) e conclua. O Google Analytics pode ficar desativado.

### 2. Ativar o login com Google

1. No menu lateral: **Criação > Authentication > Vamos começar**.
2. Aba **Método de login > Google > Ativar**. Escolha seu e-mail de suporte e salve.

### 3. Criar o banco de dados (Firestore)

1. No menu: **Criação > Firestore Database > Criar banco de dados**.
2. Local: escolha `southamerica-east1 (São Paulo)`.
3. Comece no **modo de produção**.
4. Abra a aba **Regras**, apague o que estiver lá, cole o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.

### 4. Pegar a configuração do app

1. Na tela inicial do projeto, clique no ícone **</>** (Web) para adicionar um app web.
2. Dê um apelido (ex: `planner`). Não precisa marcar o Firebase Hosting.
3. O Firebase mostra um bloco `const firebaseConfig = { ... }`. Copie os valores para o arquivo `firebase-config.js`, no lugar de `COLE_AQUI` e dos campos vazios.

Esses valores não são senhas. Quem protege os dados são o login e as regras do passo 3.

### 5. Publicar no GitHub Pages

1. Crie uma conta em https://github.com (se ainda não tiver) com seu e-mail pessoal.
2. Clique em **New repository**, nome `planner-2027`, marque **Public** e crie.
3. Clique em **uploading an existing file** e envie: `index.html`, `fundo2.jpg`, `firebase-config.js`, `firestore.rules`, `README.md` e `CONTEXTO.md`. Clique em **Commit changes**.
4. Vá em **Settings > Pages**. Em "Source", escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
5. Em 1 a 2 minutos o endereço aparece no topo da página: `https://SEU-USUARIO.github.io/planner-2027/`.

### 6. Autorizar o endereço no Firebase

1. No Firebase: **Authentication > Configurações > Domínios autorizados > Adicionar domínio**.
2. Adicione `SEU-USUARIO.github.io` (sem `https://` e sem o `/planner-2027`).

### 7. Usar

1. Abra o endereço do GitHub Pages e clique em **Entrar com Google** (embaixo das páginas).
2. A etiqueta deve mostrar **Sincronizado na sua conta**.
3. No celular, abra o mesmo endereço, entre com a mesma conta Google e pronto. Dica: no navegador do celular, use "Adicionar à tela inicial" para abrir como um app.

## Etiqueta de sincronização

- **Sincronizado na sua conta**: tudo salvo no Firebase.
- **Salvando...**: enviando a última alteração.
- **Sem conexão**: salvo no aparelho, envia quando a internet voltar.
- **Entre com sua conta Google**: você não está logada, os dados ficam só neste navegador.

## Backup

Na página **Índice** (ao lado da capa) há os botões **Exportar backup**, que baixa um arquivo `.json` com todos os dados, e **Importar backup**, que restaura um arquivo salvo. Vale exportar uma vez por mês.

## Observações

- O mês **Dezembro 2026 (teste)** some sozinho em 01/01/2027 e seus dados são apagados. Os dias 28 a 31 de dezembro continuam, porque fazem parte da primeira semana de janeiro.
- Não edite a mesma página em dois aparelhos ao mesmo tempo: vale o que foi salvo por último.
- Para atualizar o planner depois, substitua o `index.html` no GitHub (Add file > Upload files). Os dados não são afetados.
