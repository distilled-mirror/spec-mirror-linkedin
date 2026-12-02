# Generate an Access Token using Postman - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

## Summary

The full process your application will need to implement for 3-legged tokens is described in [Authorization Code Flow](../../shared/authentication/authorization-code-flow). The steps outlined below describe the process for using the public LinkedIn Marketing Solutions Postman workspace to generate OAuth tokens for testing.

### Step 1 - Application

Go to the [LinkedIn Developer Portal](https://www.linkedin.com/developers/apps), select the app you'll be using, click the "Auth" tab, and locate your Client ID and Client Secret. Please note these values for use later during this process.

![The LinkedIn Developer Portal Auth tab showing the Client ID and Client Secret fields](../../media/linkedin-auth-tab.png)

### Step 2 - Auth Settings

From the same "Auth" tab, scroll to the bottom of the page. Under "OAuth 2.0 Settings", add the Postman callback URLs `https://oauth.pstmn.io/v1/callback` and `https://oauth.pstmn.io/v1/browser-callback` to your Redirect URL list.

Caution

- Postman uses the term "Callback URL"
- LinkedIn uses the term "Redirect URL"

![The OAuth 2.0 Settings section on the LinkedIn Auth tab showing the Redirect URL field with Postman callback URLs added](../../media/postman-callback-url.png)

### Step 3 - Fork Collections and Environments

Navigate to LinkedIn's public Postman workspaces:

[![Try in Postman](../../media/postman-button.png)](https://www.postman.com/linkedin-developer-apis/workspace/linkedin-marketing-solutions-versioned-apis/overview)

Choose the LinkedIn Marketing Solutions workspace and fork the collections and relevant environments of interest. Each collection will have an environment it should be used with. For example, the Campaign Management collection should be used with the `campaign-management-env` environment.

#### Fork a Postman Collection

New! On the LinkedIn Marketing Solutions overview page, choose a 'Run in Postman' button to fork a collection and environment bundle or see how to manually fork each separately below.

Fork a collection:

> 
> This video shows how to fork a collection in the LinkedIn Marketing Solutions Postman workspace by clicking the three-dot menu next to a collection and selecting "Fork Collection", then naming your fork and choosing a workspace destination.

Fork an environment:

> 
> This video shows how to fork an environment in Postman by clicking the three-dot menu next to an environment and selecting "Fork Environment", then naming your fork and choosing a workspace destination.

### Step 4 - Fill in Environment Variables

Fill in the environment variables as necessary. Values for Client ID and Client Secret are required to get an access token in the next step.

![The Postman environment variables panel showing fields for Client ID, Client Secret, and other required variables](../../media/postman-environment-variables.png)

### Step 5 - Headers

Each collection in the LinkedIn Marketing Solutions workspace will have its OAuth 2.0 Authorization settings pre-populated with the correct URLs, environment variables, and scopes to be able to successfully run the requests within the Use Cases folder. Ensure that the correct environment is selected and click "Get new access token":

- Grant Type: Authorization Code
- Callback (Redirect) URL: `https://oauth.pstmn.io/v1/browser-callback`
    - Note the Callback URL should be `https://oauth.pstmn.io/v1/callback` with the "Authorize using browser" box checked if you're using the Postman Desktop app.
- Auth URL: `https://www.linkedin.com/oauth/v2/authorization`
- Access Token URL: `https://www.linkedin.com/oauth/v2/accessToken`
- Client ID: {using the client\_id from the environment variables}
- Client Secret: {using the client\_secret from the environment variables}
- Scope: {`rw_ads,r_basicprofile,w_organization_social,w_member_social,rw_organization_admin`}
- Client Authentication: Send client credentials in body

![The Postman OAuth 2.0 authorization configuration panel with grant type, callback URL, auth URL, access token URL, client credentials, and scope fields filled in](../../media/postman-get-access-token.png)

### Step 6 - Identity Authentication

Postman will take you to the LinkedIn authorization page, where you may be prompted to log into LinkedIn. Click "Allow" to authorize the request. The prompt on the authorization page is dictated by the requested scopes in the previous step.

![The LinkedIn authorization page prompting the user to allow or deny the requested OAuth scopes](../../media/postman-authorization-page.png)

### Step 7 - Use Token

Postman will then display your access token to be used for testing. Choose the 'Use Token' button to set this as the currently used token. The token will automatically be propagated to all requests within this collection.

> 
> This video shows Postman displaying the generated access token after successful authorization, and demonstrates clicking the "Use Token" button to apply it to all requests in the collection.

### Step 8 - Testing

Tip

When you first click on a collection name, the documentation pane on the right side opens by default. On the bottom right, click 'view complete collection documentation' to gain a high-level overview of the documentation in the collection. Modify the language of the example requests in this view.

![The Postman collection documentation pane showing a high-level overview of available requests](../../media/postman-documentation.png)![The Postman code snippets panel showing example API requests in multiple programming languages](../../media/postman-code-snippets.png)

Finally, send a request within the Use Cases folder. Ensure the correct environment is selected and that any environment variables used in the request are set in the associated environment. For example, in the screenshot below, the request uses the `campaign-management-token` and `sponsoredaccount_id` variables from the `campaign-management-env` environment.

Learn more about Postman Environments in [Postman's online documentation](https://learning.postman.com/docs/sending-requests/managing-environments/)

![A Postman request from the Use Cases folder with the correct environment selected and environment variables such as campaign-management-token and sponsoredaccount_id populated](../../media/postman-send-request.png)

To see an example sample response, view the saved example ![A Postman saved example response showing a sample API response body for a LinkedIn Marketing Solutions request](../../media/postman-example-response.png)