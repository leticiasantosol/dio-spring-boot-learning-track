# API de Controle Financeiro com Spring AI

Projeto desenvolvido como desafio final do módulo **Spring AI** da trilha de Spring Boot da Digital Innovation One (DIO).

A aplicação permite registrar e consultar despesas financeiras por meio de requisições REST e comandos de voz processados com Inteligência Artificial.

## Funcionalidades

- Cadastro de transações financeiras.
- Consulta de transações por categoria.
- Transcrição de áudio para texto.
- Interpretação de comandos financeiros utilizando IA.
- Execução de operações por meio de Tool Calling.
- Conversão das respostas da IA em áudio MP3.
- Persistência de dados utilizando PostgreSQL.

## Como funciona

O fluxo principal de processamento por voz funciona da seguinte maneira:

1. O usuário envia um arquivo de áudio.
2. O Spring AI utiliza o modelo de transcrição da OpenAI para converter o áudio em texto.
3. O ChatClient envia a mensagem ao modelo de IA.
4. O modelo interpreta a intenção do usuário e seleciona a ferramenta correspondente.
5. A ferramenta executa o caso de uso responsável por registrar ou consultar transações.
6. O resultado é convertido em áudio e retornado ao usuário em formato MP3.

## Tecnologias utilizadas

- Java 21
- Spring Boot
- Spring AI
- Spring Web
- Spring Data JPA
- PostgreSQL
- Gradle
- OpenAI API

## Arquitetura do projeto

O projeto mantém uma arquitetura em camadas, separando as responsabilidades:

- **Domain:** contém as entidades, categorias e contratos do domínio.
- **Application:** contém os casos de uso responsáveis pelas operações financeiras.
- **Infrastructure:** contém as implementações de persistência e integrações externas.
- **HTTP:** disponibiliza os endpoints REST e a integração com o processamento de áudio.

## Endpoints

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/transactions` | Registra uma transação |
| GET | `/transactions/{category}` | Consulta transações por categoria |
| POST | `/transactions/ai` | Processa um comando de voz |

### Categorias disponíveis

- `GROCERIES`: mercado e alimentos.
- `PHARMA`: farmácia e medicamentos.
- `AUTO`: despesas relacionadas a automóveis.

### Exemplo de cadastro

**POST** `/transactions`

```json
{
  "description": "Compra no mercado",
  "category": "GROCERIES",
  "amount": 5000
}
```

O valor é informado em centavos. Portanto, `5000` representa R$ 50,00.

### Processamento por áudio

**POST** `/transactions/ai`

Envie um arquivo de áudio utilizando `multipart/form-data`, com o campo `file`.

A resposta é gerada em formato MP3.

## Configuração e execução

### Pré-requisitos

- Java 21
- PostgreSQL
- Chave de API da OpenAI

### 1. Configurar o banco de dados

Crie um banco de dados PostgreSQL chamado:

```sql
CREATE DATABASE budgeting;
```

Configure as seguintes variáveis de ambiente:

- `DB_USERNAME`: usuário do PostgreSQL.
- `DB_PASSWORD`: senha do PostgreSQL.
- `OPENAI_API_KEY`: chave de API da OpenAI.

**Importante:** não compartilhe ou envie sua chave de API para o GitHub.

### 2. Executar a aplicação

No terminal, acesse a pasta `05-spring-ai` e execute:

```bash
.\gradlew.bat build
```

Depois, inicie a aplicação:

```bash
.\gradlew.bat bootRun
```

A API estará disponível em:

`http://localhost:8080`

## Aprendizados

Este projeto explora a integração de Inteligência Artificial em uma aplicação Spring Boot, utilizando Spring AI para processamento de linguagem natural, transcrição de áudio, geração de voz e Tool Calling.

Também reforça conceitos de arquitetura em camadas, separação de responsabilidades, persistência de dados e desenvolvimento de APIs REST.

## Referências

- [Spring AI Documentation](https://docs.spring.io/spring-ai/reference/index.html)
- [Spring AI ChatClient](https://docs.spring.io/spring-ai/reference/api/chatclient.html)
- [Spring AI Tool Calling](https://docs.spring.io/spring-ai/reference/api/tools.html)
- [OpenAI Platform](https://platform.openai.com/)
- [Repositório original da DIO](https://github.com/digitalinnovationone/dio-spring-boot-learning-track)
