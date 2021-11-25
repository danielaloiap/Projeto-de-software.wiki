Welcome to the Projeto-de-software wiki!
***
* Aluguel de Carros
* Ator principal: Cliente
* Objetivo: Considere um sistema de aluguel de veículos online. Este sistema de aluguel de veículos online deve interagir com o sistema da Operadora de Cartões de Crédito e com o agendamento do horário e local.

Nesta interação você encontra alguns passos importantes para este cenário:

> 1. Buscar seu veículo desejado: encontrar seu veículo;
> 2. Agendar o local e o horário: agendar a localidade e agendar o horário;
> 3. Fornecer informações de pagamento: fornecer a forma de pagamento desejado para as despesas decorrentes;
> 4. Fornecer dados cliente: fornecer os seus dados e de endereço de residência e de correspondência.

Considere o cenário de uso realizar o aluguel do veículo, apresentado a seguir:

Realizar o aluguel de veículos

* Cenário principal

> 1. O cliente acessa o link "Aluguel de veículo" na página inicial do aluguel de veículos
> 2. O sistema apresenta os modelos de veículos, listando também os horários e os locais disponíveis para agendar
> 3. O cliente seleciona o tipo de veículo e o agendamento que deseja
> 4. O sistema apresenta a página para informação do que foi agendado
> 5. O cliente confirma as informações mostradas pelo sistema
> 6. O sistema apresenta o valor total da compra
> 7. O cliente seleciona a opção de comprar
> 8. O sistema informa para o cliente se cadastrar
> 9. O cliente informa identificação e senha
> 10. O sistema realiza a validação do cliente
> 11. O sistema inicia o aluguel do veículo para o cliente
> 12. O sistema solicita a forma de pagamento
> 13. O cliente informa os dados de pagamento
> 14. O sistema valida a forma de pagamento
> 15. O sistema salva o agendamento do aluguel do veículo e atualiza o veículo e o agendamento na tabela
> 16. O sistema emite um protocolo do aluguel para a retirada do veículo.

O caso de uso é encerrado.

* Fluxos alternativos

> 1. Veículos não disponíveis para agendamento
> 2. Locais e horários não disponíveis para retirada do veículo 