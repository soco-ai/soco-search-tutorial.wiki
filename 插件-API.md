Plugin APIs allow you to add any additional meta-information when indexing. You can create and modify your plugins on your Dashboard on the Plugin Page and connect to the endpoint. 

## Create the API endpoint
First, you need to create the API endpoint. We support the POST method using the RESTful API and the GRPC method. When Soco-search index documents, we call the API endpoint that a user defined via the UI.  

### POST method
The API should listen the Post method with specific body. We process data batch-by-batch, so the api body should accept the batch input. Here is an example input body. the "data" field has a list of dictionaries with "value" and "configs". 

```
{
  "data": [
    {
      "value": "say hello", "configs":{"lang";"en}
    },
    {
      "value": "say hi", "configs":{"lang";"en}
    },
    .......
  ]
}
```
The API should process this input format and return as the follows:
```
{
  "resp": [
    {
      "positive": 1.0
    },
    {
      "negative": 0.8
    },
    .......
  ]
}
```
the return should contain "resp" with a list with specific type that defined in the mappings. The example above shows when type is term_score. 



## Create New Plugin in the UI

To create a new plugin, simply click on the create new plugin button and then enter the name of the plugin.

After the plugin is created, you will be directed to the plugin details page. You can then add information about this plugin. All the information you entered will be saved automatically once you exit the input section.

### Description： 

You can create a description for your plugin to help you understand what this plugin is for. 

### Url: 
The api endpoint url

### Method: 
We support "POST" and "GRPC"

### Type: 
the output data type from plugins

### Header: 
The api header if applicable

### Example Input: 
an example input to test if the api works
