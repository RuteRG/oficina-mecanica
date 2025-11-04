# 🛠️ Oficina Mecânica – Esquema Conceitual

Este projeto apresenta o modelo conceitual de um sistema de gerenciamento de ordens de serviço para uma oficina mecânica. Ele foi desenvolvido como parte de um desafio de modelagem de dados.

## 📌 Contexto

Clientes levam veículos à oficina para consertos ou revisões. Cada veículo é atribuído a uma equipe de mecânicos, que identifica os serviços necessários e preenche uma ordem de serviço (OS). A OS inclui data de emissão, data de conclusão, status, valor total, serviços executados e peças utilizadas. O cliente autoriza a execução, e a mesma equipe realiza os serviços.

## 📐 Entidades principais

- Cliente
- Veículo
- Mecânico
- Equipe
- Ordem de Serviço
- Serviço
- Peça

## 🔗 Relacionamentos

- Cliente possui vários veículos
- Veículo está vinculado a uma equipe
- Ordem de Serviço está ligada a um veículo e a uma equipe
- OS contém vários serviços e peças
- Equipe é composta por vários mecânicos

## 🧠 Script SQL

O script SQL está incluído no repositório e representa a estrutura física do banco de dados com base no modelo conceitual.

## 🖼️ Diagrama ER

O diagrama entidade-relacionamento está disponível na imagem `Entidade e Atributos.png`.

## 📚 Observações

Algumas decisões foram tomadas para complementar a narrativa:
- Adição de campo `Autorizada` na OS
- Criação de tabelas associativas para relacionamentos N:N
- Inclusão de atributos como `Valor_Referencia` e `Subtotal` para cálculo de valores

---
