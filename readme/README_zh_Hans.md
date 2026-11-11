# Elasticsearch

[English](../README.md)

- **作者** [quicksandzn](https://github.com/quicksandznzn)
- **源码** https://github.com/quicksandznzn/dify-plugin-elasticsearch
- **版本** 0.0.8
- **类型** 工具

在 Dify 中查询 Elasticsearch 索引和创建文档。支持 Elasticsearch 7.17 及以上版本。

## 配置连接

1. 在 Dify 工作区打开 Elasticsearch 插件，进入授权配置。
2. 点击 **API Key 授权配置**。填写凭据名称和 Elasticsearch 地址，并选择实例使用的鉴权方式（无鉴权、API Key 或基础认证）。
3. 填写所选方式需要的凭据，按连接配置设置 **是否验证证书**，然后保存。

![Dify 中的 Elasticsearch 授权配置表单](../_assets/img-5.png)

## 在工作流中使用多套凭据

1. 打开插件的授权下拉菜单，为每个需要使用的连接添加一套凭据，并分别命名。
2. 在工作流中添加 **Elasticsearch Query** 或 **Elasticsearch Create** 节点，在节点设置中选择对应实例的凭据。
3. 如果同一个工作流要连接另一个实例，再添加一个 Elasticsearch 节点，并选择另一套凭据。

截图中保存了两套凭据，名称分别为 `v1` 和 `v2`。带有 **DEFAULT** 标记的是默认凭据。

![Dify 中保存的两套 Elasticsearch 凭据，v1 为默认凭据](../_assets/multiple-credentials.png)

## 使用示例

### 查询索引

填写索引名称，再输入 JSON 查询。例如，`{"match_all":{}}` 会匹配指定索引中的所有文档。

![Elasticsearch 查询节点示例](../_assets/img-2.png)

### 创建文档

填写索引名称和文档 ID，再输入 JSON 格式的文档内容。

![Elasticsearch 创建文档节点示例](../_assets/img-3.png)
