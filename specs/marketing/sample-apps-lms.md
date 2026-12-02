# Marketing Sample Application - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

The Marketing Sample Application provides ready-to-use code that you can use to try out RESTful API calls to LinkedIn's OAuth and marketing APIs. For example, you can use the sample application to fetch an authenticated user's ad account and role profile to confirm access. This version of the sample application is based on Java. In addition, the sample application code is scalable and customizable so that you can try different application configurations. The sample application is your first step in your development journey using the marketing APIs. The below image displays the marketing sample application:

![marketing sample app](../media/lms-sample-app.png)

The sample application contains client and server components for managing LinkedIn API requests. The server creates and stores an access token, enabling API access via the client. Download or clone the sample application and try out some marketing APIs, as shown in the demo.

The sample application uses the following development tools:

- Spring Boot: provides the web server framework [https://spring.io/projects/spring-boot].
- LinkedIn OAuth 2.0: user authorization and API authentication.
- Maven: app building and management.
- Java: requires SE 7 or later versions for development.

## Prerequisites

- Download the OAuth sample application from [Sample Application Repository](https://github.com/linkedin-developers/java-sample-application).
- Configure the [OAuth Sample Application](../shared/authentication/sample-applications) before using the Marketing Sample Application.

## Try the Marketing Solutions Sample Application

1. In your browser, open the client: `http://localhost:8989/marketing`
2. Explore the marketing sample application using the demo below. The demo contains clickable areas on the screen, which you can use to navigate.

Note

Reset the demo by refreshing the page.