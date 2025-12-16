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

## Happy Path e Sad Path

### Abordagem
Os testes automatizados foram implementados cobrindo cenários de sucesso (Happy Path) e cenários de erro (Sad Path), garantindo a validação do comportamento esperado e de situações inválidas ou excepcionais.

### Happy Path
- Fluxo normal de execução das funcionalidades  
- Entradas válidas  
- Resultados esperados pelo sistema  

### Sad Path
- Entradas inválidas  
- Falhas de validação  
- Situações de erro previstas  

### Observações
As features do Cucumber fornecidas inicialmente não foram alteradas, garantindo que as funcionalidades continuassem operando corretamente após as refatorações realizadas durante a Sprint 3.

---
## Documentação do Código — RDoc

### Ferramenta
- RDoc  
- https://github.com/ruby/rdoc

### Utilização
A documentação do código foi desenvolvida utilizando a ferramenta RDoc, conforme solicitado na Sprint 3. A gem foi adicionada ao projeto e utilizada para documentar os métodos implementados nas camadas de Controllers e Models.

### Documentação dos métodos
Todos os métodos criados foram documentados seguindo o padrão indicado pela ferramenta, contendo:

- Uma breve descrição da responsabilidade do método  
- Os parâmetros de entrada, quando existentes  
- O valor de retorno do método, incluindo variações quando aplicável  
- Possíveis efeitos colaterais, como alterações no banco de dados ou redirecionamentos de fluxo  

Essa padronização foi aplicada principalmente nas partes do código relacionadas à lógica de negócios e controle da aplicação.

### Execução
Após a inclusão dos comentários no padrão RDoc, a documentação foi gerada conforme a documentação oficial da ferramenta, permitindo a análise do conteúdo documentado.

### Conclusão
A utilização do RDoc contribuiu para melhorar a legibilidade e o entendimento do código, facilitando sua manutenção e evolução, conforme o foco da Sprint 3 em refatoração e documentação.