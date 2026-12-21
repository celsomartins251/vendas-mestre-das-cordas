# Loja Oficial Celso Martins

Site publicado pelo GitHub Pages a partir deste repositório.

## Edição da loja
1. Abra a loja e toque no ícone de engrenagem.
2. Entre com a mesma conta de professor usada na plataforma Dicas de Música.
3. Cadastre aplicativos, e-books, cursos e materiais. Informe o link de checkout Kiwify em cada produto.
4. Para que as alterações apareçam a todos os visitantes, o Firestore precisa aceitar leitura pública e escrita apenas para contas cadastradas na coleção `teachers`.

## Configuração do Firestore (uma única vez)
No Firebase Console, abra Firestore Database > Regras. Revise e integre as regras do arquivo `firestore.rules` às regras atuais do projeto. Não substitua regras existentes de alunos, materiais ou demais coleções: mantenha-as e acrescente somente os blocos `lojaConfig` e `lojaProdutos` e a função `isTeacher()` (se ainda não existir).

As regras deste arquivo permitem leitura pública apenas do catálogo da loja e limitam alterações a usuários autenticados cujo UID exista em `teachers`. Elas não alteram as permissões das demais coleções.

## Cópia de segurança
No painel administrativo, use **Exportar catálogo JSON** para guardar uma cópia dos dados. A importação restaura os dados no painel e tenta sincronizá-los com o Firestore.

## Checkout
Os botões de compra só aparecem quando o produto tiver um link de checkout válido. Cadastre os links individuais gerados pela Kiwify; nenhum link genérico foi inventado.
