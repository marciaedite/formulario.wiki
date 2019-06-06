code>

<! DOCTYPE html>
<html>
<cabeça>
  <title> LANÇAMENTO DE NOTAS </ title>
  <meta charset = "utf-8">
</ head>
<body>

<form method = "post" enctype = "multiparte / dados de formulário">
  <fieldset id = "upload">
  <legend> Concurso de fotografia </ legend>

  <table border = "0">
    <tr>
      <td> <label for = "idFoto"> Foto </ label> </ td>
      <td> <tipo de entrada = "arquivo" nome = "foto" id = "idFoto" obrigatório = ""> </ td>
    </ tr>

    <tr>
      <td> <label for = "idData"> Dados da clique </ label> </ td>
      <td> <input type = "date" nome = "data" id = "idData" min = "2017-01-01" max = "2017-12-31" required = ""> </ td>
    </ tr>

    <tr>
      <td> <label for = "idCategoria"> Categoria </ label> </ td>
      <td>
      <select name = "categoria" id = "idCategoria">
        <option value = "N"> Natureza </ option>
        <option value = "P"> Pessoas </ option>
        <valor da opção = "C"> Cidades </ option>
      </ select>
      </ td>
    </ tr>

    <tr>
      <td> <label for = "idDescricao"> Descrição da foto </ label> </ td>
      <td> <tipo de entrada = "texto" nome = "descricao" id = "idDescricao" required = "" size = "50"> </ td>
    </ tr>

    <tr>
      <td> <label for = "idNome"> Nome do autor </ label> </ td>
      <td> <tipo de entrada = "texto" nome = "nome" id = "idNome" size = "50" required = ""> </ td>
    </ tr>

    <tr>
      <td> <label for = "idEmail"> E-mail do autor </ label> </ td>
      <td> <tipo de entrada = "email" name = "email" id = "idEmail" size = "50" required = ""> </ td>
    </ tr>

    <tr>
      <td> </ td>
      <td> <input type = "checkbox" nome = "autorizacao" id = "idAutorizacao"> Autorizo ​​o uso da fotografia </ td>
    </ tr>

    <tr>
      <td> </ td>
      <td> <tipo de entrada = "enviar" nome = "enviar" valor = "Enviar"> </ td>
    </ tr>
  </ table>
  </ fieldset>
</ form>_## ### # _

</ body>
</ html>


</ code>
