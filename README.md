# Recrutamento PATHBIT - Desafio de Desenvolvimento .NET Level 2

[Português (Brasil)](README.md) · [English](README.en.md) · [Español](README.es.md)

## Introdução

Desenvolva uma solução em C# .NET 8 (ou superior) composta por uma WebAPI, uma WebApplication e um Serviço para disparo de emails.

## Pré-requisitos

Este repositório contém o enunciado. Crie sua própria solução com os três projetos descritos abaixo.

- **SDK do .NET 8 ou superior.** Instale o SDK e confira as versões disponíveis com `dotnet --list-sdks`. Para a interface, instale as ferramentas do framework que você escolher, quando ele exigir. [Baixar o SDK do .NET](https://dotnet.microsoft.com/download)
- **Git.** Use para versionar a solução e entregar o link do repositório. [Baixar Git](https://git-scm.com/downloads)
- **MongoDB e RabbitMQ.** Para cada serviço, escolha a opção hospedada ou em contêiner local. Use MongoDB Atlas ou MongoDB em Docker para o banco. Use CloudAMQP ou RabbitMQ em Docker para a fila. Instale Docker se escolher contêineres locais. [MongoDB Atlas](https://www.mongodb.com/free-cloud-database) · [MongoDB em Docker](https://www.mongodb.com/docs/manual/administration/install-community-docker/) · [CloudAMQP](https://www.cloudamqp.com/) · [Imagem oficial do RabbitMQ](https://hub.docker.com/_/rabbitmq) · [Instalar Docker](https://docs.docker.com/get-started/get-docker/)
- **Envio de e-mail e consulta de CEP.** Prepare o acesso a um dos provedores de e-mail, SendGrid ou Mailgun. Durante o cadastro, a API consulta o ViaCEP. [SendGrid](https://www.twilio.com/en-us/sendgrid) · [Mailgun](https://www.mailgun.com/) · [ViaCEP](https://viacep.com.br/)

## Especificação

### Projetos

1. **WebAPI**: Integração da aplicação, oferecendo o serviço de cadastro.
2. **WebApplication**: Interface web para realização do cadastro do cliente.
3. **Serviço de Disparo de Email**: Envia email de notificação após conclusão do cadastro.

### Cadastro

O cadastro do cliente será dividido em 4 partes:

1. **Dados básicos**
    - Nome
    - Data de nascimento
    - CPF
    - Email
    - Telefone
2. **Dados financeiros**
    - Renda
    - Patrimônio
3. **Dados de endereço**
    - Rua
    - Número
    - Bairro
    - Cidade
    - Estado
    - CEP
4. **Dados de segurança**
    - Senha
    - Confirmação de senha

#### Requisitos da API

- Armazene os dados cadastrais em um banco de dados MongoDB. Use [MongoDB Atlas](https://www.mongodb.com/free-cloud-database) gratuito ou Docker local.
- Consulte o CEP no serviço [ViaCep.com.br](https://viacep.com.br/).
- Valide:
    - CPF
    - Se o cliente é maior de idade conforme regras brasileiras
    - Formato de email e telefone
    - Renda + Patrimônio > 1000,00
- Armazene apenas o HASH da senha no banco de dados.
- Após conclusão do cadastro, envie uma mensagem para a fila `cadastro.em.analise.email` do RabbitMQ. Use [CloudAMQP](https://www.cloudamqp.com/) gratuito ou Docker local.

#### Requisitos da WebApplication

- Use qualquer framework web (ASP.NET Razor Pages, WebForms, Pure HTML5, React, Angular, etc.).
- Divida o cadastro conforme os 4 passos informados.
- Após a última etapa, direcione o usuário para uma página informando que o cadastro está em análise.

#### Requisitos do Serviço de Disparo de Email

- Conecte-se à fila `cadastro.em.analise.email` do RabbitMQ.
- Ao receber uma mensagem, envie um email para o cliente:

    ```
    Olá {{nome}},

    O seu cadastro está em análise e em breve você receberá um e-mail com novas atualizações sobre seu cadastro.

    Atenciosamente,

    Equipe PATHBIT
    ```

- Use [SendGrid](https://www.twilio.com/en-us/sendgrid) ou [Mailgun](https://signup.mailgun.com/new/signup) para envio dos emails.

## Como conferir sua solução

- Inicie a API, a aplicação web e o serviço de e-mail conforme o README da sua solução. Confira a comunicação com o MongoDB e a fila `cadastro.em.analise.email`.
- Com dados fictícios, percorra as quatro etapas e confirme que um cadastro válido grava os dados e leva à tela de cadastro em análise. Experimente também um cadastro que falhe em uma das validações descritas no enunciado.
- Após concluir um cadastro válido, confira a publicação da mensagem e o envio do e-mail pelo serviço. Use um endereço de teste que você controla para verificar o conteúdo da notificação.

## Entrega

Ao concluir o desafio, organize o código em um repositório Git e envie o link para a equipe de recrutamento. Documente os passos para execução do projeto e quaisquer outras informações que considere relevantes.

Boa sorte!

## Exemplo

![Fluxo de cadastro com armazenamento, fila RabbitMQ e envio de e-mail](https://github.com/user-attachments/assets/3a5d42ab-2ebb-407a-8d31-150b7d01a5fd)

No exemplo, a API grava o cadastro e publica a mensagem no RabbitMQ. O consumidor envia o e-mail e atualiza o status. O diagrama usa SendGrid, uma das opções do enunciado.

---

## Configuração dos agentes de código

Para recriar a configuração de agentes depois de clonar o repositório, use Node.js 24 ou superior com npm. [Baixar Node.js](https://nodejs.org/en/download).

```console
node .pbai4devs/scripts/sincronizar-agentes/SCRIPT.mjs
node .pbai4devs/scripts/sincronizar-agentes/SCRIPT.mjs --check
```

A seleção fica em `.pbai4devs/project.json`. O segundo comando verifica se os arquivos locais dos agentes estão atualizados.

---

## Contributing and Branch Protection

Para sugerir correções no enunciado, abra uma [issue](https://github.com/pathbit/pathbit-dotnet-test-level-2/issues) ou envie um pull request do seu fork para `master` e aguarde a revisão. Para entregar a solução, siga as instruções da seção [Entrega](#entrega).

---

## 📄 License

Este repositório não inclui um arquivo de licença. Para dúvidas sobre o uso ou a redistribuição do enunciado, consulte a Pathbit.

---

Developed with ❤️ by [Pathbit](https://www.pathbit.com.br/)
