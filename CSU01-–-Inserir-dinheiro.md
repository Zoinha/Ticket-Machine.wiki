<html>
<body>
<!--StartFragment-->

 
--
Identificador | CSU01
Nome | Inserir dinheiro
Atores | Cliente
Sumário | Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.
Complexidade | Médio
Regras de Negócio | N/D
Pré-condição | N/D
Pós-condição | O valor inserido é adicionado ao saldo total disponível
Pontos de Inclusão | N/D
Pontos de Extensão | N/D

<!--EndFragment-->
</body>
</html>Identificador	CSU01
Nome	Inserir dinheiro
Atores	Cliente
Sumário	Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.
Complexidade	Médio
Regras de Negócio	N/D
Pré-condição	N/D
Pós-condição	O valor inserido é adicionado ao saldo total disponível
Pontos de Inclusão	N/D
Pontos de Extensão	N/D
[Fluxo Principal](https://github.com/Rafael-Sabugari/Source-Code-Inspection/wiki/CSU01-%E2%80%93-Inserir-dinheiro#fluxo-principal)
Ações do Ator	Ações do Sistema
1. O Cliente insere uma nota de papel-moeda	
2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.
3. O Sistema valida a nota de papel-moeda inserida.
4. O Sistema adiciona o valor ao saldo disponível.
5. O Sistema informa que a nota de papelmoeda foi aceita.
6. O sistema informa o saldo atual. Caso de Uso é encerrado.
[Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda](https://github.com/Rafael-Sabugari/Source-Code-Inspection/wiki/CSU01-%E2%80%93-Inserir-dinheiro#fluxo-de-exce%C3%A7%C3%A3o-1-3a-o-sistema-n%C3%A3o-valida-a-nota-de-papel-moeda)
Ações do Ator	Ações do Sistema
1. O Sistema devolve a nota de papel-moeda.
2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.
3. O Cliente retira a nota de papel-moeda.	
4. Volta ao passo 6 do Fluxo Principal.