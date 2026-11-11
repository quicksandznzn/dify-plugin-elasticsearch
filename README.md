# Elasticsearch

[Simplified Chinese](readme/README_zh_Hans.md)

- **Author:** [quicksandzn](https://github.com/quicksandznzn)
- **Source:** https://github.com/quicksandznzn/dify-plugin-elasticsearch
- **Version:** 0.0.8
- **Type:** Tool

Query Elasticsearch indices and create documents from Dify. Supports Elasticsearch 7.17 and later.

## Set up a connection

1. Open the Elasticsearch plugin in your Dify workspace and open its authorization settings.
2. Select **API Key Authorization Configuration**. Enter a name and the Elasticsearch endpoint, then choose the authentication method your instance uses (**No Auth**, **API Key**, or **Basic Auth**).
3. Fill in the credentials for your chosen method and set **Verify Certs** for your endpoint. Save the configuration.

![Elasticsearch authorization form in Dify](_assets/img-5.png)

## Use multiple credentials in a workflow

1. Open the plugin's **Authorizations** menu and repeat the setup for each connection you want to use. Give each credential a distinct name.
2. Add an **Elasticsearch Query** or **Elasticsearch Create** node to your workflow. In the node's settings, select the credential for the Elasticsearch instance that node should use.
3. To use a different connection in the same workflow, add another Elasticsearch node and select a different credential.

The screenshot shows two saved credentials named `v1` and `v2`. The **Default** badge shows which credential is set as the default.

![Two saved Elasticsearch credentials in Dify, with v1 set as the default](_assets/multiple-credentials.png)

## Examples

### Query an index

Set the index name and enter a query as JSON. For example, `{"match_all":{}}` matches all documents in the selected index.

![Elasticsearch Query node example](_assets/img-2.png)

### Create a document

Set the index name and document ID, then enter the document as a JSON object.

![Elasticsearch Create node example](_assets/img-3.png)

**Contributors**

<a href="https://github.com/quicksandznzn/dify-plugin-elasticsearch/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=quicksandznzn/dify-plugin-elasticsearch" />
</a>
