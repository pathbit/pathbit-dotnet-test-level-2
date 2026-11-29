# PATHBIT Recruiting - .NET Development Challenge Level 2

[Português (Brasil)](README.md) · [English](README.en.md) · [Español](README.es.md)

## Introduction

Develop a solution in C# with .NET 8 or later that includes a Web API, a web application, and an email delivery service.

## Prerequisites

This repository contains the challenge brief. Create your own solution with the three projects described below.

- **.NET SDK 8 or later.** Install the SDK and use `dotnet --list-sdks` to check which versions are available. For the user interface, install the tools required by the framework you choose. [Download the .NET SDK](https://dotnet.microsoft.com/download)
- **Git.** Use it to track your solution and submit the repository link. [Download Git](https://git-scm.com/downloads)
- **MongoDB and RabbitMQ.** For each service, choose a hosted service or a local container. Use MongoDB Atlas or MongoDB in Docker for the database. Use CloudAMQP or RabbitMQ in Docker for the queue. Install Docker if you choose local containers. [MongoDB Atlas](https://www.mongodb.com/free-cloud-database) · [MongoDB in Docker](https://www.mongodb.com/docs/manual/administration/install-community-docker/) · [CloudAMQP](https://www.cloudamqp.com/) · [Official RabbitMQ image](https://hub.docker.com/_/rabbitmq) · [Install Docker](https://docs.docker.com/get-started/get-docker/)
- **Email delivery and postal code lookup.** Set up access to either SendGrid or Mailgun for email. The API queries ViaCEP during registration. [SendGrid](https://www.twilio.com/en-us/sendgrid) · [Mailgun](https://www.mailgun.com/) · [ViaCEP](https://viacep.com.br/)

## Specification

### Projects

1. **Web API.** Integrate the application and provide the registration service.
2. **Web application.** Provide the web interface for customer registration.
3. **Email delivery service.** Send an email notification after registration is complete.

### Registration

Customer registration is divided into four parts.

1. **Basic information**
    - Name
    - Date of birth
    - CPF (Brazilian taxpayer ID)
    - Email
    - Phone number
2. **Financial information**
    - Income
    - Assets
3. **Address**
    - Street
    - Street number
    - Neighborhood
    - City
    - State
    - Postal code
4. **Security**
    - Password
    - Password confirmation

#### API Requirements

- Store registration data in MongoDB. Use the free [MongoDB Atlas](https://www.mongodb.com/free-cloud-database) option or a local Docker container.
- Look up the postal code with [ViaCEP](https://viacep.com.br/).
- Validate all of the following.
    - CPF
    - Whether the customer is of legal age under Brazilian rules
    - Email and phone number formats
    - Income + assets > 1,000.00
- Store only the password hash in the database.
- When registration is complete, send a message to the RabbitMQ queue `cadastro.em.analise.email`. Use the free [CloudAMQP](https://www.cloudamqp.com/) option or a local Docker container.

#### Web Application Requirements

- Use any web framework (ASP.NET Razor Pages, WebForms, plain HTML5, React, Angular, etc.).
- Divide registration into the four listed steps.
- After the last step, direct the customer to a page stating that the registration is under review.

#### Email Delivery Service Requirements

- Connect to the RabbitMQ queue `cadastro.em.analise.email`.
- When the service receives a message, send the customer the notification below.

    ```
    Olá {{nome}},

    O seu cadastro está em análise e em breve você receberá um e-mail com novas atualizações sobre seu cadastro.

    Atenciosamente,

    Equipe PATHBIT
    ```

- Use [SendGrid](https://www.twilio.com/en-us/sendgrid) or [Mailgun](https://signup.mailgun.com/new/signup) to send the emails.

## How to Verify Your Solution

- Start the API, the web application, and the email service according to your solution's README. Check the connections to MongoDB and the `cadastro.em.analise.email` queue.
- Use fictitious data to complete the four steps. Check that a valid registration saves the data and leads to the page stating that the registration is under review. Also try a registration that fails one of the validations in the brief.
- After completing a valid registration, confirm that the message is published and that the service sends the email. Use a test address you control to verify the notification.

## Submission

When you complete the challenge, organize the code in a Git repository and send the link to the recruiting team. Document how to run the project and any other information you consider relevant.

Good luck!

## Example

![Registration flow with storage, a RabbitMQ queue, and email delivery](https://github.com/user-attachments/assets/3a5d42ab-2ebb-407a-8d31-150b7d01a5fd)

In this example, the API stores the registration and publishes a message to RabbitMQ. The consumer sends the email and updates the status. The diagram uses SendGrid, one of the options in the brief.

---

## Coding agent setup

Use Node.js 24 or later with npm to recreate the agent setup after cloning the repository. [Download Node.js](https://nodejs.org/en/download).

```console
node .pbai4devs/scripts/sincronizar-agentes/SCRIPT.mjs
node .pbai4devs/scripts/sincronizar-agentes/SCRIPT.mjs --check
```

The selection is stored in `.pbai4devs/project.json`. The second command checks whether the local agent files are up to date.

---

## Contributing and Branch Protection

To suggest changes to the challenge brief, open an [issue](https://github.com/pathbit/pathbit-dotnet-test-level-2/issues) or submit a pull request from your fork to `master` and wait for review. To submit your solution, follow the [Submission](#submission) instructions.

---

## 📄 License

This repository contains no license file. Contact Pathbit with questions about using or redistributing the challenge brief.

---

Developed with ❤️ by [Pathbit](https://www.pathbit.com.br/)
