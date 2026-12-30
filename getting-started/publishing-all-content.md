---
description: >-
  Often at a project launch there is a desire to publish all content at once.
  This explains how you publish all content, or all content on a single model.
---

# Publishing All Content

To publish all the latest versions of content items on a content instance make an authenticated get request a described below. Please note, this is not reversible and it will publish all drafted versions.

Publish All endpoints runs against the default language, to publish alternative languages you must send the `lang` option with the language code you wish to publish.&#x20;

Note these endpoints queue individual publishing requests which process at 1,200 a minute.

The response lists the ZUID of every item that was queued in `itemsQueued`. `publishAllContent` skips any model it can't read and still returns a 200, so compare the list with your content to check that nothing is missing.

{% hint style="warning" %}
These endpoints need a user's session token, or an [access token](../quick-start-guide/instance-settings.md#access-tokens) for the instance that is allowed to publish.

For a launch, use an access token. A session token expires after 20 minutes without use, which can happen while your items wait in the queue.
{% endhint %}

#### Publish All Content

Will iterate through each model of an instance, and queue all items for publishing.

{% swagger baseUrl="https://us-central1-zesty-prod.cloudfunctions.net/publishAllContent" path="" method="get" summary="Publish All Content" %}
{% swagger-description %}
Publishes the latest version of every content item in every content model on an instance. 
{% endswagger-description %}

{% swagger-parameter in="header" name="Authorization" type="string" required="true" %}
bearer XXXXXXXXXXXXX ... your session token (the APP_SID cookie) or an access token for the instance
{% endswagger-parameter %}

{% swagger-parameter in="query" name="instanceZUID" type="string" required="true" %}
8-xyz-xyz ... This Zesty Unique Identifier can be found in accounts.zesty.io by clicking into your instance's setting
{% endswagger-parameter %}

{% swagger-parameter in="query" name="lang" %}
The language code variant, example: es-MX. Defaults to en-US
{% endswagger-parameter %}

{% swagger-response status="200" description="Expand to see response example" %}
{% code lineNumbers="true" %}
```json
{
    "totalQueued": 3,
    "itemsQueued": [
        "7-a1b2c3-d4f5g6",
        "7-a1b2c4-h7j8k9",
        "7-a1b2c5-l1m2n3"
    ],
    "estimatedTotalQueueTimeInSeconds": 0.15,
    "instanceZUID": "8-f48cf3a682-7dthvk",
    "contentLanguage": "en-US",
    "modelZUID": null,
    "message": "3 items queued to publish for instance 8-f48cf3a682-7dthvk. Each item will publish in a queue over the next ~0.00 minutes. If there are many items queued before this request, it may take longer."
}
```
{% endcode %}
{% endswagger-response %}
{% endswagger %}

#### Publish All Model Content

Will iterate through each item in a specific single content model and queue them for publishing.

{% swagger baseUrl="https://us-central1-zesty-prod.cloudfunctions.net/publishAllModelContent" path="" method="get" summary="Publish All Model Content" %}
{% swagger-description %}
Publishes the latest version of every content item in one content model. Without `modelZUID`, it returns a 400 and publishes nothing.
{% endswagger-description %}

{% swagger-parameter in="header" name="Authorization" type="string" required="true" %}
bearer XXXXXXXXXXXXX ... your session token (the APP_SID cookie) or an access token for the instance
{% endswagger-parameter %}

{% swagger-parameter in="query" name="modelZUID" type="string" required="true" %}
6-d0497c-h9jhcq ... The model zuid of all the content you want to publish
{% endswagger-parameter %}

{% swagger-parameter in="query" name="instanceZUID" type="string" required="true" %}
8-xyz-xyz ... This Zesty Unique Identifier can be found in accounts.zesty.io by clicking into your instance's setting
{% endswagger-parameter %}

{% swagger-parameter in="query" name="lang" %}
The language code variant, example: es-MX. Default to en-US
{% endswagger-parameter %}

{% swagger-response status="200" description="Expand to see response example" %}
{% code lineNumbers="true" %}
```json
{
    "totalQueued": 3,
    "itemsQueued": [
        "7-a1b2c3-d4f5g6",
        "7-a1b2c4-h7j8k9",
        "7-a1b2c5-l1m2n3"
    ],
    "estimatedTotalQueueTimeInSeconds": 0.15,
    "instanceZUID": "8-f48cf3a682-7dthvk",
    "contentLanguage": "en-US",
    "modelZUID": "6-852420-2mhz4v",
    "message": "3 items queued to publish for instance 8-f48cf3a682-7dthvk. Each item will publish in a queue over the next ~0.00 minutes. If there are many items queued before this request, it may take longer."
}
```
{% endcode %}
{% endswagger-response %}
{% endswagger %}
