# Selección de personal de PATHBIT - Desafío de desarrollo .NET nivel 2

[Português (Brasil)](README.md) · [English](README.en.md) · [Español](README.es.md)

## Introducción

Desarrolla una solución en C# con .NET 8 o posterior que incluya una API web, una aplicación web y un servicio de envío de correos electrónicos.

## Requisitos previos

Este repositorio contiene el enunciado. Crea tu propia solución con los tres proyectos que se describen a continuación.

- **SDK de .NET 8 o posterior.** Instala el SDK y comprueba las versiones disponibles con `dotnet --list-sdks`. Para la interfaz, instala las herramientas que requiera el framework elegido. [Descargar el SDK de .NET](https://dotnet.microsoft.com/download)
- **Git.** Úsalo para versionar la solución y entregar el enlace del repositorio. [Descargar Git](https://git-scm.com/downloads)
- **MongoDB y RabbitMQ.** Para cada servicio, elige la opción alojada o un contenedor local. Usa MongoDB Atlas o MongoDB en Docker para la base de datos. Usa CloudAMQP o RabbitMQ en Docker para la cola. Instala Docker si eliges contenedores locales. [MongoDB Atlas](https://www.mongodb.com/free-cloud-database) · [MongoDB en Docker](https://www.mongodb.com/docs/manual/administration/install-community-docker/) · [CloudAMQP](https://www.cloudamqp.com/) · [Imagen oficial de RabbitMQ](https://hub.docker.com/_/rabbitmq) · [Instalar Docker](https://docs.docker.com/get-started/get-docker/)
- **Envío de correos y consulta de códigos postales.** Prepara el acceso a uno de los proveedores de correo, SendGrid o Mailgun. Durante el registro, la API consulta ViaCEP. [SendGrid](https://www.twilio.com/en-us/sendgrid) · [Mailgun](https://www.mailgun.com/) · [ViaCEP](https://viacep.com.br/)

## Especificación

### Proyectos

1. **API web.** Integra la aplicación y ofrece el servicio de registro.
2. **Aplicación web.** Proporciona la interfaz web de registro del cliente.
3. **Servicio de envío de correo.** Envía una notificación por correo al completar el registro.

### Registro

El registro del cliente se divide en cuatro partes.

1. **Datos básicos**
    - Nombre
    - Fecha de nacimiento
    - CPF (identificación fiscal brasileña)
    - Correo electrónico
    - Teléfono
2. **Datos financieros**
    - Ingresos
    - Patrimonio
3. **Datos de dirección**
    - Calle
    - Número
    - Barrio
    - Ciudad
    - Estado
    - Código postal
4. **Datos de seguridad**
    - Contraseña
    - Confirmación de la contraseña

#### Requisitos de la API

- Guarda los datos de registro en MongoDB. Usa la opción gratuita de [MongoDB Atlas](https://www.mongodb.com/free-cloud-database) o un contenedor local de Docker.
- Consulta el código postal con [ViaCEP](https://viacep.com.br/).
- Valida todos estos datos.
    - CPF
    - Mayoría de edad del cliente según las reglas brasileñas
    - Formato del correo electrónico y el teléfono
    - Ingresos + patrimonio > 1000,00
- Guarda únicamente el hash de la contraseña en la base de datos.
- Al completar el registro, envía un mensaje a la cola `cadastro.em.analise.email` de RabbitMQ. Usa la opción gratuita de [CloudAMQP](https://www.cloudamqp.com/) o un contenedor local de Docker.

#### Requisitos de la aplicación web

- Usa cualquier framework web (ASP.NET Razor Pages, WebForms, HTML5 puro, React, Angular, etc.).
- Divide el registro en los cuatro pasos indicados.
- Después del último paso, dirige al cliente a una página que indique que el registro está en revisión.

#### Requisitos del servicio de envío de correo

- Conéctate a la cola `cadastro.em.analise.email` de RabbitMQ.
- Cuando el servicio reciba un mensaje, envía al cliente la siguiente notificación.

    ```
    Olá {{nome}},

    O seu cadastro está em análise e em breve você receberá um e-mail com novas atualizações sobre seu cadastro.

    Atenciosamente,

    Equipe PATHBIT
    ```

- Usa [SendGrid](https://www.twilio.com/en-us/sendgrid) o [Mailgun](https://signup.mailgun.com/new/signup) para enviar los correos.

## Cómo verificar tu solución

- Inicia la API, la aplicación web y el servicio de correo según el README de tu solución. Comprueba la comunicación con MongoDB y con la cola `cadastro.em.analise.email`.
- Completa los cuatro pasos con datos ficticios. Comprueba que un registro válido guarda los datos y lleva a la pantalla que indica que el registro está en revisión. Prueba también un registro que no supere una de las validaciones del enunciado.
- Después de completar un registro válido, comprueba la publicación del mensaje y el envío del correo por parte del servicio. Usa una dirección de prueba que controles para verificar la notificación.

## Entrega

Al terminar el desafío, organiza el código en un repositorio Git y envía el enlace al equipo de selección. Documenta los pasos de ejecución y cualquier otra información que consideres pertinente.

¡Buena suerte!

## Ejemplo

![Flujo de registro con almacenamiento, una cola RabbitMQ y envío de correo](https://github.com/user-attachments/assets/3a5d42ab-2ebb-407a-8d31-150b7d01a5fd)

En este ejemplo, la API guarda el registro y publica un mensaje en RabbitMQ. El consumidor envía el correo y actualiza el estado. El diagrama usa SendGrid, una de las opciones del enunciado.

---

## Configuración de los agentes de código

Usa Node.js 24 o posterior con npm para recrear la configuración de agentes después de clonar el repositorio. [Descargar Node.js](https://nodejs.org/en/download).

```console
node .pbai4devs/scripts/sincronizar-agentes/SCRIPT.mjs
node .pbai4devs/scripts/sincronizar-agentes/SCRIPT.mjs --check
```

La selección se guarda en `.pbai4devs/project.json`. El segundo comando comprueba si los archivos locales de los agentes están actualizados.

---

## Contributing and Branch Protection

Para proponer correcciones al enunciado, abre una [incidencia](https://github.com/pathbit/pathbit-dotnet-test-level-2/issues) o envía una pull request desde tu fork a `master` y espera la revisión. Para presentar tu solución, sigue las instrucciones de [Entrega](#entrega).

---

## 📄 License

Este repositorio carece de archivo de licencia. Si tienes preguntas sobre el uso o la redistribución del enunciado, consulta a Pathbit.

---

Developed with ❤️ by [Pathbit](https://www.pathbit.com.br/)
