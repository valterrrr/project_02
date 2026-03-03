# project_02
•	Acesse seu GitHub
•	Crie novo repositório: minha-pagina-pessoal
•	Marque ✅ Add a README file
•	Crie o repositório
   Parte B -  Primeiro Commit: Estrutura Base:
•	Clique em “Create new file”
•	Nome index.html
•	Conteúdo:
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Minha Página</title>
</head>
<body>
    <h1>Bem-vindo!</h1>
</body>
</html>
4. Mensagem de commit: feat: adiciona estrutura HTML inicial
5. Descrição estendida: cria arquivo index.html com estrutura básica HTML5 incluindo meta charset e título 
6. Commit changes
[11:37, 24/02/2026] Alini Ferreira: Parte C – Segundo Commit: Informações Pessoais
•	Clique no arquivo index.html
•	Clique no ícone de lápis (editar)
•	Adicione dentro do <body>:
<section id="sobre">
        <h2>Sobre Mim</h2>
        <p>Meu nome é [Seu Nome] e sou estudante de desenvolvimento.</p>
        <p>Estou aprendendo Git e GitHub!</p>
    </section>
4. Mensagem: feat: adiciona seção sobre mim
5. Commit changes
Parte D – Terceiro Commit: Estilização
1.	Crie novo arquivo style.css
body {
    font-family: Arial, sans-serif;
    max-width: 800px;
    margin: 0 auto;
    padding: 20px;
}

h1 {
    color: #333;
    border-bottom: 2px solid #007bff;
}

#sobre {
    background-color: #f8f9fa;
    padding: 20px;
    border-radius: 8px;
}

2.	Mensagem: feat: adiciona arquivo CSS com estilos básicos
3.	Commit changes
Parte E: Quarto Commit: Conectar CSS:
1.	Edite index.html
2.	Adicione dentro <head>:


<link rel="stylesheet" href="style.css">
3.	Mensagem: fix: conecta arquivo CSS ao HTML
4.	Descrição: o CSS estava criado mas não referenciado no HTML. Adiciona link tag para aplicar estilos
5.	Commit changes
