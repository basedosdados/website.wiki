# GitHub

## Actions

Ferramenta responsável pelas automações nas etapas de validação e ou verificação no estágio de deploy do website. Consulte mais detalhes sobre esta ferramenta na [documentação oficial](https://docs.github.com/pt/actions).

Hoje temos os seguintes fluxos de trabalho configurado no repositório `website`:

### Continuous Integration

Nesta etapa de construção é realizado os testes, atualmente sendo compostos por testes unitários e de formatação.

A etapa é iniciada assim que o repositório recebe uma nova branch e ou novos commits nas branches já existentes.

Hoje a validação automática consiste nos códigos escritos em python (arquivos de extensão `.py` ou `.ipynb`).

Para obter mais detalhes sobre o status do fluxo de trabalho, consulte o status do mesmo através da [interface do GitHub](https://github.com/basedosdados/website/actions/workflows/ci.yml).

![Imagem: Diagrama de fluxo: Action CI](images/infrastructure/github/actions/bd_gh_action_continuous_integartion.png)
