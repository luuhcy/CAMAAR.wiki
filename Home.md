# Projeto CAMAAR

## Integrantes do Grupo

* Delma Nogueira de Jesus – 222035705
* Marcus Vinícius Ramalho de Sousa – 170109852
* Marco Aurélio Gonçalves Fonseca – 221021509
* Luciana Alves Pereira – 231003489
---

## Escopo do Projeto

O sistema CAMAAR tem como objetivo gerenciar formulários de avaliação utilizados em turmas do SIGAA.
As principais funcionalidades envolvem:

* Criar templates e formulários
* Importar dados do SIGAA (CSV/JSON)
* Permitir login e gestão de usuários
* Responder formulários
* Gerar relatórios administrativos
* O sistema atende dois perfis: Administrador e Participante.
---
## Papéis da Sprint

* **Product Owner (PO):** Delma
* **Scrum Master (SM):** Luciana
* **Developers:** Marcussssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssssss e Erick
---
## Política de Branching

É utilizado a política Git Flow, com os seguintes ramos principais:

* main – versão estável
* develop – integrações da sprint
* feature/<nome-da-feature> – desenvolvimento de funcionalidades
* hotfix/* – correções urgentes
* release/* – preparação para entrega

---

## Funcionalidades a Serem Desenvolvidas + Responsáveis

A partir das 13 histórias e cenários BDD, estas são as funcionalidades planejadas:

| Nº | Funcionalidade | Responsável |
|----|----------------|-------------|
| 1 | Editar e excluir templates | Marco |
| 2 | Visualizar templates | Luciana |
| 3 | Visualizar resultados dos formulários | Marco |
| 4 | Visualizar formulários pendentes | Marco |
| 5 | Atualizar base de dados (SIGAA CSV) | Luciana |
| 6 | Definir senha | Luciana |
| 7 | Login do usuário | Luciana |
| 8 | Criar formulário baseado em template | Marco |
| 9 | Criar template | Luciana |
| 10 | Gerar relatório do ADM| Marcus|
| 11 | Cadastrar usuários via CSV | Luciana/Marcus|
| 12 | Responder formulário | Marco/Delma |
| 13 | Importar dados do SIGAA (JSON) | Luciana/ Marcus |

---

## Regras de Negócio (RN)

- **RN01** — Templates editados não alteram formulários já criados.  
- **RN02** — Templates só podem ser gerenciados por administradores.  
- **RN03** — Erros de carregamento bloqueiam visualização/edição de templates.  
- **RN04** — Resultados só podem ser visualizados se houver respostas.  
- **RN05** — Participante vê apenas formulários pendentes das suas turmas.  
- **RN06** — Base SIGAA só pode ser atualizada com arquivos válidos (CSV ou JSON).  
- **RN07** — Importação deve impedir duplicações e dados inválidos.  
- **RN08** — Importação só pode ser executada por administradores.  
- **RN09** — Senha só pode ser definida via link válido enviado pelo sistema.  
- **RN10** — Senhas fracas ou inválidas devem ser rejeitadas.  
- **RN11** — Login diferencia menus de admin e participante.  
- **RN12** — Formulário só é criado se ao menos uma turma for selecionada.  
- **RN13** — Template só é criado com todos os campos obrigatórios preenchidos.  
- **RN14** — Relatório CSV só é gerado se houver respostas.  
- **RN15** — Relatório não é gerado quando arquivo estiver vazio ou inválido.  
- **RN16** — Cadastro via CSV valida campos antes de inserir no sistema.  
- **RN17** — Envio do formulário exige preenchimento obrigatório de todos os campos.

---

## Pontuação das Histórias de Usuário (Velocity)

| História | Descrição | Pontos |
|---------|-----------|--------|
| 1 | Edição e delegação de templates | 5 |
| 2 | Visualização dos templates criados | 3 |
| 3 | Visualização de resultados dos formulários | 5 |
| 4 | Visualização de formulários pendentes | 3 |
| 5 | Atualizar base de dados do SIGAA (CSV) | 8 |
| 6 | Sistema de definição de senha | 5 |
| 7 | Sistema de Login | 3 |
| 8 | Criar formulário baseado em template | 5 |
| 9 | Criar template de formulário | 5 |
| 10 | Gerar relatório CSV | 8 |
| 11 | Cadastrar usuários via CSV | 5 |
| 12 | Responder formulário | 3 |
| 13 | Importar dados do SIGAA (JSON) | 8 |

**Total de Pontos da Sprint:** **71 pontos**