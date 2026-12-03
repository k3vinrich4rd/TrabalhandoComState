# Design Pattern State
> 📘 Repositório de estudo · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- Padrão State: `PessoaModel` muda de comportamento conforme o humor (`sentimentos/Feliz`, `MudancaHumor`)
- Separação entre modelo e teste (`testepessoa/TestePessoa.java`)

## Stack
- Java · projeto IntelliJ (sem Maven/Gradle)

## Como rodar
Sem build: abra a pasta no IntelliJ e rode `src/testepessoa/TestePessoa.java`.

## Por onde começar a ler
- [`src/sentimentos/MudancaHumor.java`](src/sentimentos/MudancaHumor.java) — contrato do estado
- [`src/sentimentos/Feliz.java`](src/sentimentos/Feliz.java) — um estado concreto
- [`src/testepessoa/TestePessoa.java`](src/testepessoa/TestePessoa.java) — exemplo executável

## O que eu faria diferente hoje
- Cobrir as transições de estado com JUnit 5.
- Implementar os estados como `enum` com comportamento ou `sealed interface`.
