Notas da Versão e Atualização do plugin


Versão 2.0 - 27/04/2022
Atualizado por Carlos Manfredo e Marcus Vinicius

Alterações:

	incluída Função de Criação de menu personalizado no arquivo Functions.php
		início do código linha 102
		Fim do código Linha 113
	
	Criação do campo Email no ACF
		Grupo de Campos: EMAIL
		Campo: Lista de Email - lista_de_email - Repetidor
		SubCampo: Email - email_relatorio - Texto
		
		Regras: 
			Pagina de Opções é igual a Email para Relatório
			Função do usuário atual é igual a SuperAdmin


	Editadas Entradas no arquivo integracao-sici.php com os seguintes comentários:
		//Testa se Existe a lista de email
		//enquanto houver email cadastrado ele segue a função
		// INJETA O EMAIL cadastrado no ACF
		


** OBSERVAÇÕES:
O sistema envia um email para agendaportalrio@gmail.com com cópia para todos os emails cadastrados no Email para Relatório.
