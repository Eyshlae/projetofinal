# Projeto Final

Site em PHP com HTML e CSS, com cadastro e login de clientes e administradores, carrinho de compras e produtos organizados por categorias: anel, bags, broches, camiseta, moletons, pulseira, quadros e vinil.

## Tecnologias

- PHP
- MySQL
- HTML e CSS

## Como executar

1. Instale o XAMPP ou o Laragon.
2. Inicie os módulos **Apache** e **MySQL**.
3. Copie a pasta do projeto para dentro de `htdocs` (XAMPP) ou `www` (Laragon).
4. Abra o **phpMyAdmin** em `http://localhost/phpmyadmin` e crie um banco de dados chamado `connection`.
5. Importe as tabelas do arquivo `.sql` do projeto, se houver.
6. Acesse `http://localhost/projetofinal/inicio.html` no navegador.

## Configuração do banco

A conexão fica no arquivo `conexao.php`:

- Servidor: `localhost`
- Usuário: `root`
- Senha: vazia
- Banco: `connection`

Se o seu MySQL tiver outra senha, altere a variável `$senha` nesse arquivo.

## Estrutura

- `inicio.html`, `menu.html`, `cabecalho.html`: páginas de entrada e cabeçalho
- `login.php`, `logout.php`, `sessao.php`: autenticação
- `cadastro.php`, `cadastrocli.php`, `cadastroadm.php`: cadastro de usuários
- `adm.php`, `cadadm.php`, `delprod.php`, `excluir.php`: área de administração
- `carrinho.php`, `addcarrinho.php`, `vercarro.php`: carrinho de compras
- `relatocli.php`: relatório de clientes
- Pastas por categoria (`anel/`, `bags/`, `vinil/` etc.): produtos e imagens

## Observação

A pasta `moletons/imagem` não está incluída neste repositório por causa de nomes de arquivo muito longos, que o Windows não aceita.