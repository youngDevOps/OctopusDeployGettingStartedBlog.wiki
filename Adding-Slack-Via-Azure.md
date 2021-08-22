# Adding Slack 

## Introduction 

Within Octopus Deploy you can use **Subscription based webhooks** to notify you different things within Octopus Deploy. 
One Example of this is when a Deployment is complete.

In this example, we will be using **Slack **as our endpoint to receive messages. **Azure functions** in the backend with **Github actions** to build the function.


## Configuring a Webhook within Octopus Subscriptions

You can configure a **subscription** within Octopus to do a whole host of things. In this example we will send a slack message to any events that occur against:

- **User**
- **User Role**
- **Scoped User Role**

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/1st(Subsscription+configuration).PNG)

Initially, the **Payload URL** is set to a value on **RequestBin**. This provides access to the **JSON** being sent by Octopus before the function is built.

## Configuring the Slack App

A **slack app** must be configured to enable a message to be sent through to Slack.

- In Slack (Online log in, not apps), go to [Your Apps](https://api.slack.com/apps) and click Create New App.
- Enter an **app name**, select your **Development Slack Workspace** of choice and click **Create App**:

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/2nd+(Create+Slack+App).PNG)

- Select **Incoming Webhooks** from the **Add features and functionality** secion:

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/3+(Webhooks).PNG)

- Click **Add New Webhook to Workspace**

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/4+(New+webhook+to+workspace).PNG)

- Select the Slack channel to post the Octopus Deploy Messages in:

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/5+(Slack+Channel).PNG)

- Copy the **webhook URL**, this is the value for the **SLACK_URL_APIKEY** environment variable on the **Azure Function App**:

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/6+(Webhook+URL).PNG)

# Adding Azure

## Create the Function App in Azure 

The **function app** can be created via the [Azure Portal ](https://portal.azure.com/#home) or the [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/?view=azure-cli-latest)

For this example, we will be using the [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-windows?tabs=azure-cli). You need to download and log in to your Azure Account.

- Create the** resource group** to contain the **Function App**:

`az group create -l westeurope -n OctopusFunctions`

- Create the** storage account** for the **Function App** to use:

`az storage account create -n octofuncstorage -g OctopusFunctions --sku Standard_LRS -l westeurope`

- Create the **Function App** itself:

`az functionapp create -g OctopusFunctions -n SubscriptionHandler -s octofuncstorage --functions-version 3 --runtime dotnet  --consumption-plan-location westeurope`

## Adding the Function App Code:

An **Octopus Subscription** has been created and set up to **RequestBin**. Below is the resulting **JSON payload** following creation of a new **Service Account User**:

`{
    "Timestamp": "2020-04-16T15:19:42.5410789+00:00",
    "EventType": "SubscriptionPayload",
    "Payload": {
        "ServerUri": "https://samples.octopus.app",
        "ServerAuditUri": "https://samples.octopus.app/#/configuration/audit?triggerGroups=Document&documentTypes=Users&documentTypes=UserRoles&documentTypes=ScopedUserRoles&from=2020-04-16T15%3a19%3a11.%2b00%3a00&to=2020-04-16T15%3a19%3a42.%2b00%3a00",
        "BatchProcessingDate": "2020-04-16T15:19:42.3149941+00:00",
        "Subscription": {
            "Id": "Subscriptions-21",
            "Name": "User and User Role Change Alert",
            "Type": 0,
            "IsDisabled": false,
            "EventNotificationSubscription": {
                "Filter": {
                    "Users": [],
                    "Projects": [],
                    "ProjectGroups": [],
                    "Environments": [],
                    "EventGroups": [
                        "Document"
                    ],
                    "EventCategories": [],
                    "EventAgents": [],
                    "Tenants": [],
                    "Tags": [],
                    "DocumentTypes": [
                        "Users",
                        "UserRoles",
                        "ScopedUserRoles"
                    ]
                },
                "EmailTeams": [],
                "EmailFrequencyPeriod": "01:00:00",
                "EmailPriority": 0,
                "EmailDigestLastProcessed": null,
                "EmailDigestLastProcessedEventAutoId": null,
                "EmailShowDatesInTimeZoneId": "UTC",
                "WebhookURI": "https://xxxxxxxx.x.pipedream.net",
                "WebhookTeams": [],
                "WebhookTimeout": "00:00:10",
                "WebhookHeaderKey": null,
                "WebhookHeaderValue": null,
                "WebhookLastProcessed": "2020-04-16T15:19:11.3637275+00:00",
                "WebhookLastProcessedEventAutoId": 53624
            },
            "SpaceId": "Spaces-142",
            "Links": {
                "Self": {}
            }
        },
        "Event": {
            "Id": "Events-55136",
            "RelatedDocumentIds": [
                "Users-322"
            ],
            "Category": "Created",
            "UserId": "Users-27",
            "Username": "xxxxxxxx@octopus.com",
            "IsService": false,
            "IdentityEstablishedWith": "Session cookie",
            "UserAgent": "OctopusClient-js/2020.2.2",
            "Occurred": "2020-04-16T15:19:14.9925786+00:00",
            "Message": "User SubTest Service Account has been created ",
            "MessageHtml": "User <a href='#/configuration/users/Users-322'>SubTest Service Account</a> has been created ",
            "MessageReferences": [
                {
                    "ReferencedDocumentId": "Users-322",
                    "StartIndex": 5,
                    "Length": 23
                }
            ],
            "Comments": null,
            "Details": null,
            "SpaceId": null,
            "Links": {
                "Self": {}
            }
        },
        "BatchId": "b2bdb09f-872a-4bc1-8272-ab2334de3660",
        "TotalEventsInBatch": 2,
        "EventNumberInBatch": 1
    }
}
`



In the above **JSON sample**, the items used in the slack message are:

- **Payload.Event.Message**
- **Payload.Event.SpaceId**
- **Payload.Event.Username**
- **Payload.ServerUri**

To utilise these items easily, you need to create a class **OctoMessage** to hold them:

`using System;
using Newtonsoft.Json;

namespace Octopus
{
    [JsonConverter(typeof(JsonPathConverter))]
    public class OctoMessage
    {
        [JsonProperty("Payload.Event.Message")]
        public string Message {get;set;}
        
        [JsonProperty("Payload.Event.SpaceId")]
        public string SpaceId {get;set;}

        [JsonProperty("Payload.Event.Username")]
        public string Username {get;set;}

        [JsonProperty("Payload.ServerUri")]
        public string ServerUri{get;set;}

        public string GetSpaceUrl(){
            return string.Format("{0}/app#/{1}",ServerUri,SpaceId);
        }        
    }
}
`
You then need to have a second class **SlackClient** to take the message date and send it to slack:

`public class SlackClient
{
    private readonly Uri _uri;
    private readonly Encoding _encoding = new UTF8Encoding();
    
    public SlackClient(string slackUrlWithAccessToken)
    {
        _uri = new Uri(slackUrlWithAccessToken);
    }
    
    public string PostMessage(string text)
    {
        Payload payload = new Payload()
        {
            Text = text
        };
        
        return PostMessage(payload);
    }
    
    public string PostMessage(Payload payload)
    {
        string payloadJson = JsonConvert.SerializeObject(payload);
        
        using (WebClient client = new WebClient())
        {
            var data = new NameValueCollection();
            data["payload"] = payloadJson;
    
            var response = client.UploadValues(_uri, "POST", data);
            
            return _encoding.GetString(response);
        }
    }
}
`

The main class of the function **OctopusSlackHttpTrigger**, will receive the HTTP message, take the request message body and deserialize it into an **OctoMessage** object. Next, it will build the message text and send it through to Slack using a **SlackClient** object:

`public static class OctopusSlackHttpTrigger
{
    [FunctionName("OctopusSlackHttpTrigger")]
    public static async Task<IActionResult> Run(
        [HttpTrigger(AuthorizationLevel.Function, "post", Route = null)] HttpRequest req,
        ILogger log)
    {
        var client = new SlackClient(Environment.GetEnvironmentVariable("SLACK_URI_APIKEY"));

        var data = await new StreamReader(req.Body).ReadToEndAsync();
        
        var octoMessage = JsonConvert.DeserializeObject<OctoMessage>(data);
        var slackMessage = string.Format(
                                "{0} (by {1}) - <{2}|Go to Octopus>", 
                                octoMessage.Message, 
                                octoMessage.Username,
                                octoMessage.GetSpaceUrl());

        try
        {
            var responseText = client.PostMessage(text: slackMessage);                
            return new OkObjectResult(responseText);
        }
        catch (System.Exception ex)
        {
            log.LogError(ex.Message);
            return new BadRequestObjectResult(ex.Message);
        }
    }
}
`

## Testing the Azure App Function

Before pushing to Azure, the function can be tested locally (Make sure the Azure functions VS Code extension is installed). The **Run** method uses the environment variable **SLACK_URL_APIKEY**, this is the value copied when the Slack app was configured. In order to use this value when debugging locally, add the value to the **local.settings.json** file:

`{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet",
    "SLACK_URI_APIKEY":"https://hooks.slack.com/services/XXXXXXXX/XXXXXX/XXXXXXXXXXXXXXX"
  }
}`

Hit **F5** to compile and run the app, A URL will be output to the terminal to which a **POST** test request can be sent:

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/7+(Azure+Compile).PNG)

You can use [Postman](https://www.postman.com/) to send a test request by passing in a test JSON payload.

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/8+Postman+test.PNG)

IF configured correctly, it should return **200 OK**, and the message will appear in Slack!

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/9+(200+ok).PNG)

## Build the Azure App Function

You can **build** your Azure functions in a number of ways. In this example, we will use [Github Actions](https://github.com/features/actions) to build the function code, package it, push it to Octopus and deploy it to Azure.

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/10+(Guthub+Action).PNG)

The** build YAML** can be found in **.github/workflows/AzureSlackFunction.yaml** in the [samples repo](http://g.octopushq.com/SamplesSubscriptionsRepo)

## Deploying the Azure App Function

The Azure Function App created here is deployed via Octopus. Using a deployment target type of Azure web app.

- Create a project to deploy your function app. The project has two steps:

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/11+(Deployment).PNG)

- Deploy the **Azure Function App**
- Set the **environment variable** for the **SLACK_URL_APIKEY**

## Test the subscription

If an **Octopus user** is changed, the change should show in an audit trail.

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/12+(Testing+Octopus).PNG)

The message will be sent from the **subscription webhook** to the **Azure Function** App in Azure and then to Slack.

![](https://octopusdeployblogimages.s3.eu-west-2.amazonaws.com/Azure+Slack/13+(Testing+Slack).PNG)



