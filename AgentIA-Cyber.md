Através do VSCode, realizei a instalação do harness Hermes para apoiar no uso e atualização de um agent da DIO. Após, baixei o respositório e o configurei no VSCode para seguir com os testes.

Foi realizado a primeira exploração, criando um arquivo com um script com uma vulnerabilidade específica e solicitado ao Hermes a análise, verificação, e correção (se houvesse necessidade) do arquivo mencionado.

arquivo com o script malicioso:

<img width="558" height="399" alt="arquivo_python_codigo_erro" src="https://github.com/user-attachments/assets/e657db8e-467b-4197-b4bf-4a8136fc3f10" />

retorno do Hermes com a validação do código vulnerável e a correção do mesmo:

<img width="253" height="372" alt="codigoerradoecorrecaodoHermes" src="https://github.com/user-attachments/assets/9f302eb3-bbec-4018-afef-16b977a52727" />

resposta do Hermes explicando o que identificou:

<img width="975" height="252" alt="respostaprimeiraperguntaHermes" src="https://github.com/user-attachments/assets/e48c3878-a934-457e-89bd-4afa5feabf27" />

Após o primeiro teste, atualizei o arquivo com o script corrigido e pedi que validasse novamente para ter certeza de que estava ok e sem vulnerabilidade

retorno do Hermes para a segunda validação:

<img width="965" height="60" alt="retornodasegundapergunta" src="https://github.com/user-attachments/assets/76260615-3fe6-49c2-b043-08a8cb16e607" />

Depois, foi realizado a atualização do pensamento do Agent, com informações básicas de segurança da informação, para que ele pudesse ter um repertório maior para ajudar com questionamentos relacionados a cibersegurança:

<img width="561" height="200" alt="criacaodepensamentodesegurancabasica" src="https://github.com/user-attachments/assets/3b6098c7-1faf-4382-9ddf-0e9e506c3725" />

Foi atualizado também, uma nova skill baseado em cibersegurança, para melhor apoio nas análises:

<img width="699" height="348" alt="atualizacaodopersonacomaskillnova" src="https://github.com/user-attachments/assets/ed0b7105-d665-47c1-bb7f-8c6186e7043d" />

Aprendemos que um Agent pode aprender novas habilidades conforme formos alimentando as skills, aplicando testes, correções, e sempre nos motivando a inovar e atualizar conforme as mudanças do mundo.