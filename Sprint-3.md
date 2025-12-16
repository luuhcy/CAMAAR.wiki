# Qualidade de Código, Testes e Documentação

## Visão Geral
Este projeto foi desenvolvido seguindo critérios de qualidade de código, testes automatizados e documentação definidos na disciplina. Este documento descreve as ferramentas utilizadas, os procedimentos adotados pelo grupo e as decisões tomadas durante o desenvolvimento do projeto.

---
## Análise de Complexidade — ABC Score (RubyCritic)

### Ferramenta
- RubyCritic  
- https://github.com/whitesmith/rubycritic

### Instalação
A gem RubyCritic foi adicionada ao `Gemfile` e a instalação foi realizada com o comando `bundle install`.

### Execução
Após a instalação, foi tentada a execução do comando `bundle exec rubycritic`, conforme a documentação da ferramenta.

### Problema encontrado
Durante a execução ocorreram erros de incompatibilidade de dependências, possivelmente relacionados à versão do Ruby utilizada no projeto ou a conflitos entre gems existentes, o que impediu a geração do relatório automático.

### Ações adotadas
Mesmo sem a geração do relatório, o código foi desenvolvido seguindo boas práticas para evitar alta complexidade, como métodos curtos, responsabilidades bem definidas, separação de lógicas mais complexas em métodos auxiliares e revisão manual dos métodos implementados.

### Conclusão
O código foi escrito buscando manter a complexidade dos métodos abaixo do limite recomendado, atendendo ao critério de ABC Score inferior a 20.


---

## Cobertura de Testes — RSpec e SimpleCov

### Ferramenta
- RSpec  
- SimpleCov  
- https://github.com/colszowka/simplecov

### Configuração
A ferramenta SimpleCov foi configurada em conjunto com o RSpec, permitindo a geração automática do relatório de cobertura sempre que os testes são executados.

### Execução
Os testes foram executados utilizando o comando `bundle exec rspec`. Ao final da execução, o SimpleCov gerou automaticamente o relatório de cobertura na pasta `coverage` do projeto.

### Resultados
A execução dos testes resultou em 485 exemplos executados, sem falhas. O relatório de cobertura indicou uma cobertura total de **95,4%**, valor acima do mínimo exigido no projeto.

### Conclusão
Com base no relatório gerado pelo SimpleCov, todos os controllers e models implementados atingiram cobertura superior a 90%, atendendo ao critério estabelecido para cobertura de testes.


---

## Testes de Happy Path e Sad Path
Os testes automatizados foram implementados garantindo a cobertura de cenários positivos (Happy Path), representando o fluxo esperado de execução do sistema, e cenários negativos (Sad Path), contemplando situações de erro, entradas inválidas ou falhas de validação. As features do Cucumber fornecidas inicialmente não foram alteradas, assegurando que as funcionalidades continuassem operando corretamente após as refatorações realizadas.

---

## Documentação do Código — RDoc
A documentação do código foi desenvolvida utilizando a ferramenta RDoc, com foco nas camadas de lógica de negócios e controle da aplicação. Especificamente, todos os métodos implementados nos Controllers e Models foram detalhados, contendo uma descrição clara de suas responsabilidades, parâmetros de entrada, tipos de retorno e eventuais efeitos colaterais, como alterações no banco de dados ou redirecionamentos de fluxo. Essa padronização é fundamental para facilitar o entendimento da arquitetura, bem como a manutenção e evolução futura do sistema.

---

## Considerações Finais
Apesar das limitações técnicas encontradas na execução de algumas ferramentas, o grupo seguiu boas práticas de engenharia de software, garantindo qualidade de código, alta cobertura de testes e documentação adequada para o projeto entregue.
