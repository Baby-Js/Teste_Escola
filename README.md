# Teste Escola — laboratório de testes

Exercício acadêmico destinado à prática de qualidade de software e organização de projetos de teste em C#/.NET.

## Estrutura

| Caminho | Descrição |
| --- | --- |
| App.Core/ | Projeto da aplicação |
| App.Tests/ | Projeto de testes |
| LabNUnit.sln | Solução que reúne os projetos |

A separação entre código da aplicação e testes facilita o estudo de responsabilidades, manutenção e validação de regras.

## Execução

Consulte os arquivos de projeto para identificar o SDK .NET e as dependências. Com o ambiente configurado, tente executar a suíte:

```bash
dotnet restore LabNUnit.sln
dotnet test LabNUnit.sln
```

Estado: laboratório de estudo; compilação e execução ainda precisam ser verificadas em ambiente local.
