# Arquitetura do Projeto

Este documento descreve a estrutura e as tecnologias utilizadas no projeto da CodeFactory Solutions.

## Tecnologias Utilizadas
- **Python 3.9**: Linguagem de programação utilizada para desenvolver a aplicação.
- **Flask**: Framework web leve para criação da API e das rotas da aplicação.
- **Git e GitHub**: Controle de versionamento e hospedagem do código-fonte.
- **Docker**: Containerização da aplicação para garantir portabilidade entre ambientes.
- **GitHub Actions**: Ferramenta de Integração Contínua (CI) para automatizar testes e validações.

## Estrutura de Pastas
codefactory-devops/
├── src/
│ └── app.py # Código-fonte principal da aplicação Flask
├── Dockerfile # Configuração para criação da imagem Docker
├── .github/
│ └── workflows/
│ └── ci.yml # Pipeline de Integração Contínua
└── README.md # Documentação inicial do projeto


## Fluxo de Desenvolvimento
1. Os desenvolvedores criam **branches** a partir da branch `desenvolvimento` para desenvolver novas funcionalidades.
2. As alterações são enviadas via **Pull Requests** para revisão.
3. Após a aprovação, as branches são mescladas (merge) na `desenvolvimento`.
4. Períodicamente, a `desenvolvimento` é mesclada na `main` para gerar uma nova versão estável.

## Integração Contínua
O projeto utiliza **GitHub Actions** para executar testes automáticos sempre que um novo código é enviado ao repositório. O pipeline instala as dependências e verifica se a aplicação inicia corretamente, garantindo que erros sejam identificados precocemente.

...
