# Google API 设计指南

## 简介

[文章地址](https://cloud.google.com/apis/design/)

指南适用于REST API和RPC API

[API Improvement Proposal](https://google.aip.dev)

## 面向资源的设计

### 设计流程

- 确定 API 提供的资源类型。
- 确定资源之间的关系。
- 根据类型和关系确定资源名称方案。
- 确定资源架构。
- 将最小的方法集附加到资源。

### 资源

- 一个集合包含相同类型的资源列表。 例如，一个用户拥有一组联系人。
- 资源具有一些状态和零个或多个子资源。 每个子资源可以是一个简单资源或一个集合资源。

### 方法

标准方法：List、Get‘Create、Update和Delete

### 示例

GMail API资源模型
- API 服务：gmail.googleapis.com
    - 用户集合：`users/*`。每个用户都拥有以下资源。
        - 消息集合：`users/*/messages/*`。
        - 线程集合：`users/*/threads/*`。
        - 标签集合：`users/*/labels/*`。
        - 变更历史记录集合：`users/*/history/*`。
        - 表示用户个人资料的资源：`users/*/profile`。
        - 表示用户设置的资源：`users/*/settings`。

## 资源名称

资源名称由集合ID和资源ID构成

| API 服务名称             | 集合 ID  | 资源 ID    | 集合 ID  | 资源 ID    |
| -                        | -        | -          | -        | -          |
| //storage.googleapis.com | /buckets | /bucket-id | /objects | /object-id |

## 标准方法

| 标准方法 | HTTP 映射                   | HTTP 请求正文 | HTTP 响应正文             |
| -        | -                           | -             | -                         |
| List     | GET <collection URL>        | 无            | 资源\*列表                |
| Get      | GET <resource URL>          | 无            | 资源\*                    |
| Create   | POST <collection URL>       | 资源          | 资源\*                    |
| Update   | PUT or PATCH <resource URL> | 资源          | 资源\*                    |
| Delete   | DELETE <resource URL>       | 不适用        | google.protobuf.Empty\*\* |

## 自定义方法

HTTP映射，https://service.name/v1/some/resource/name:customVerb，以冒号POST映射请求

## 标准字段

| 名称             | 类型                | 说明                                                                                                                                            |
| -                | -                   | -                                                                                                                                               |
| name             | string              | name 字段应包含相对资源名称。                                                                                                                   |
| parent           | string              | 对于资源定义和 List/Create 请求，parent 字段应包含父级相对资源名称。                                                                            |
| create_time      | Timestamp           | 创建实体的时间戳。                                                                                                                              |
| update_time      | Timestamp           | 最后更新实体的时间戳。注意：执行 create/patch/delete 操作时会更新 update_time。                                                                 |
| delete_time      | Timestamp           | 删除实体的时间戳，仅当它支持保留时才适用。                                                                                                      |
| expire_time      | Timestamp           | 实体到期时的到期时间戳。                                                                                                                        |
| start_time       | Timestamp           | 标记某个时间段开始的时间戳。                                                                                                                    |
| end_time         | Timestamp           | 标记某个时间段或操作结束的时间戳（无论其成功与否）。                                                                                            |
| read_time        | Timestamp           | 应读取（如果在请求中使用）或已读取（如果在响应中使用）特定实体的时间戳。                                                                        |
| time_zone        | string              | 时区名称。它应该是 IANA TZ 名称，例如“America/Los_Angeles”。如需了解详情，请参阅 https://en.wikipedia.org/wiki/List_of_tz_database_time_zones。 |
| region_code      | string              | 位置的 Unicode 国家/地区代码 (CLDR)，例如“US”和“419”。如需了解详情，请访问 http://www.unicode.org/reports/tr35/#unicode_region_subtag。         |
| language_code    | string              | BCP-47 语言代码，例如“en-US”或“sr-Latn”。如需了解详情，请参阅 http://www.unicode.org/reports/tr35/#Unicode_locale_identifier。                  |
| mime_type        | string              | IANA 发布的 MIME 类型（也称为媒体类型）。如需了解详情，请参阅 https://www.iana.org/assignments/media-types/media-types.xhtml。                  |
| display_name     | string              | 实体的显示名称。                                                                                                                                |
| title            | string              | 实体的官方名称，例如公司名称。它应被视为 display_name 的正式版本。                                                                              |
| description      | string              | 实体的一个或多个文本描述段落。                                                                                                                  |
| filter           | string              | List 方法的标准过滤器参数。请参阅 AIP-160。                                                                                                     |
| query            | string              | 如果应用于搜索方法（即 :search），则与 filter 相同。                                                                                            |
| page_token       | string              | List 请求中的分页令牌。                                                                                                                         |
| page_size        | int32               | List 请求中的分页大小。                                                                                                                         |
| total_size       | int32               | 列表中与分页无关的项目总数。                                                                                                                    |
| next_page_token  | string              | List 响应中的下一个分页令牌。它应该用作后续请求的 page_token。空值表示不再有结果。                                                              |
| order_by         | string              | 指定 List 请求的结果排序。                                                                                                                      |
| progress_percent | int32               | 指定操作的进度百分比 (0-100)。值 -1 表示进度未知.                                                                                               |
| request_id       | string              | 用于检测重复请求的唯一字符串 ID。                                                                                                               |
| resume_token     | string              | 用于恢复流式传输请求的不透明令牌。                                                                                                              |
| labels           | map<string, string> | 表示 Cloud 资源标签。                                                                                                                           |
| show_deleted     | bool                | 如果资源允许恢复删除行为，相应的 List 方法必须具有 show_deleted 字段，以便客户端可以发现已删除的资源。                                          |
| update_mask      | FieldMask           | 它用于 Update 请求消息，该消息用于对资源执行部分更新。此掩码与资源相关，而不是与请求消息相关。                                                  |
| validate_only    | bool                | 如果为 true，则表示仅应验证给定请求，而不执行该请求。                                                                                           |

## 错误

## 命名规则

使用的所有名称都应该具有以下特点:简单、直观、一致

## 设计模式

## 内嵌API文档

YAML文件中的文档优先于.proto中的文档



