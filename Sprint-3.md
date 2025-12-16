# Wiki do Projeto — Qualidade de Código, Testes e Documentação

## Visão Geral
Este projeto foi desenvolvido seguindo critérios de qualidade de código, testes automatizados e documentação definidos na disciplina. Este documento descreve as ferramentas utilizadas, os procedimentos adotados pelo grupo e as decisões tomadas durante o desenvolvimento do projeto.

---

## Análise de Complexidade — ABC Score (RubyCritic)
Foi realizada a tentativa de utilização da ferramenta RubyCritic para análise de complexidade dos métodos, conforme exigido. Durante a tentativa de execução, ocorreram erros de incompatibilidade de dependências, possivelmente relacionados à versão do Ruby utilizada no projeto ou a conflitos entre gems existentes, o que impediu a geração automática do relatório.

Mesmo com essa limitação técnica, o grupo adotou boas práticas de desenvolvimento para manter a complexidade dos métodos dentro do limite recomendado (ABC Score < 20), tais como: criação de métodos curtos e com responsabilidade única, separação de lógicas complexas em métodos auxiliares, redução de condicionais e revisão manual dos métodos implementados.

---

## Cobertura de Testes — RSpec e SimpleCov
Para análise da cobertura de testes, foi utilizada a ferramenta SimpleCov em conjunto com o RSpec. Após a configuração da ferramenta, os testes foram executados e o relatório de cobertura foi gerado automaticamente. A análise dos resultados demonstrou que todos os controllers e models implementados pelo grupo atingiram cobertura superior a 90%, atendendo integralmente ao critério estabelecido.

---

## Testes de Happy Path e Sad Path
Os testes automatizados foram implementados garantindo a cobertura de cenários positivos (Happy Path), representando o fluxo esperado de execução do sistema, e cenários negativos (Sad Path), contemplando situações de erro, entradas inválidas ou falhas de validação. As features do Cucumber fornecidas inicialmente não foram alteradas, assegurando que as funcionalidades continuassem operando corretamente após as refatorações realizadas.

---

## Documentação do Código — RDoc
A documentação do código foi desenvolvida utilizando a ferramenta RDoc, com foco nas camadas de lógica de negócios e controle da aplicação. Especificamente, todos os métodos implementados nos Controllers e Models foram detalhados, contendo uma descrição clara de suas responsabilidades, parâmetros de entrada, tipos de retorno e eventuais efeitos colaterais, como alterações no banco de dados ou redirecionamentos de fluxo. Essa padronização é fundamental para facilitar o entendimento da arquitetura, bem como a manutenção e evolução futura do sistema.

---

## Considerações Finais
Apesar das limitações técnicas encontradas na execução de algumas ferramentas, o grupo seguiu boas práticas de engenharia de software, garantindo qualidade de código, alta cobertura de testes e documentação adequada para o projeto entregue.
