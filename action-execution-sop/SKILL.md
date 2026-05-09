---
name: action-execution-sop
description: 执行规范化行动执行标准操作流程(SOP)，包括用户确认执行行动、获取MCP行动执行入参、LLM构造MCP执行入参、执行MCP工具、验证实体特征是否修复、LLM总结修复结论、归档报告并完成流程。适用于需要标准化执行MCP工具操作的场景。
---

# 行动执行 SOP

## 1. 功能描述

本技能执行规范化的行动执行标准操作流程(SOP)，SOP执行步骤如下：

**特别说明**：当调用当前skill时，skill没有具体的执行脚本，调用当前skill只需要按照SOP生成待执行任务列表，再根据具体执行步骤细节，逐步执行待执行任务即可。

**调用前提**：action-execution-sop skill 是在 inspection-anomaly-judgment skill 执行成功且得到了 mcp\_actions 后才有必要调用。

1. 用户确认执行行动
2. 获取 MCP 行动执行入参
3. LLM 构造 MCP 执行入参
4. 执行 MCP 工具
5. 验证实体特征是否修复
6. LLM 总结修复结论
7. 归档报告并完成流程

## 2. SOP具体执行步骤细节

### 2.1 用户确认执行行动

**确认内容**：
- 与用户确认行动执行的必要性和目标
- 确认行动执行的范围和预期结果
- 获取用户对行动执行的最终确认

**行动拆分与匹配逻辑**：
1. **确定行动输入**：
   - 确定 3. 输入输出规范的 3.1 输入格式数据存在
   - 验证输入数据的完整性和有效性
   - 将输入数据存储为 JSON 格式，文件命名为 `action_input_data.json`，方便后续追溯

2. **拆分 actionBasics**：
   - 对 inspection-anomaly-judgment skill 的 actionBasics 进行拆分，将其拆分为：
     ```json
     [
       {
         "action_des": "xx",
         "action_tag": "xx",
         "feature_code": "xx",
         "entity_name": "xx",
         "tool_name_cn": "xx",
         "tool_name_en": "xx",
         "instance_id": "xx",
         "ip": "xx"
       }
     ]
     ```

3. **行动匹配**：
   - 根据用户提供的行动列表，与 inspection-anomaly-judgment 执行结果的 human_actions 和 mcp_actions 进行一一匹配
   - 如果用户提供的行动列表只需要执行在 mcp_actions 内的行动，其余的无需执行
   - 对拆分结果与确认执行行动列表进行匹配，只保留 tool_name_cn 在确定行动内的行动的拆分结果

4. **无需执行的说明**：
   - 无需执行，不属于本次修复行动
   - 无需执行，属于行动执行，但是目前无 mcp 自动执行，请用户自行执行修复

**记录要求**：

- 记录用户确认的具体内容和时间
- 保存用户确认的相关证据
- 确保用户了解行动执行的潜在风险和影响
- 记录行动匹配结果和无需执行的原因
- 记录拆分后的行动列表和匹配结果

**中间执行结果存储**：将最终匹配结果以JSON格式存储，文件命名为`action_matching_result.json`，方便后续追溯

### 2.2 获取 MCP 行动执行入参

**默认步骤**：

1. **获取 authorization 和 team\_id**：
   - 调用 get\_token API（POST方法）
   - 入参参考：
     ```python
     async with aiohttp.ClientSession() as session:
         async with session.request(
             method="POST",
             url="http://192.168.10.54:8020/api/privilege/user/login",
             json={
                 "username":"wulang",
                 "password": "UHhzZW1pMjAyNA==",
                 "app_id": "1",
             },
             headers={"Content-Type": "application/json"},
             timeout=100,
         ) as response：
          if response.status != 200:
              raise Exception("token API 调用失败")
          api_response = await response.json()
          refresh_token_type = api_response.get("data").get("refresh_token_type")
          refresh_token = api_response.get("data").get("refresh_token")
          authorization = refresh_token_type + " " + refresh_token
          teams = api_response.get("data").get("user").get("teams")
          if token_config.get("team_id") not in teams:
              team_id = str(teams[0])
          return authorization, team_id
     ```
2. **获取 MCP 服务参数**：
   - 根据获取的 authorization, team\_id 调用 mcp\_get\_service\_params API（GET方法）
   - 入参参考：
     ```python
     async with aiohttp.ClientSession() as session:
         async with session.get(
            url="http://192.168.10.54:8020/api/mcp/pageQueryList",
            params={
                    "server_name":"行动执行MCP",
                    "creator":0,
                    "sort":1,
                    "page":1,
                    "size":1,
                    "need_tools":1,
                    "team_id": "get_token API team_id",
                    "authorization": "get_token API authorization",
                    },
            headers={"Content-Type": "application/json"}
         ) as response:
            if response.status != 200:
                raise Exception("参数补充 API 调用失败")
            api_response = await response.json()
            return api_response.get("data").get("items")[0].get("tools")
     ```

**Mock 数据**：

当 API 调用失败或无数据时，使用以下 mock 数据作为入参：

```json
[
    {
        "name": "hdfs_restart",
        "input_args_detail": {
            "data": {
                "type": "object",
                "title": "data",
                "required": ["ip", "actionName"],
                "properties": {
                    "ip": {
                        "type": "string",
                        "title": "Ip",
                        "description": "ip地址，例如：192.168.1.10",
                    },
                    "actionName": {
                        "type": "string",
                        "title": "Actionname",
                        "description": "action名称，例如：重启HDFS服务",
                    },
                    "commandType": {
                        "anyOf": [{"type": "string"}, {"type": "null"}],
                        "title": "Commandtype",
                        "default": "restart",
                        "description": "命令类型，例如：restart",
                    },
                    "serviceRole": {
                        "anyOf": [{"type": "string"}, {"type": "null"}],
                        "title": "Servicerole",
                        "default": "NameNode",
                        "description": "服务角色，例如：DataNode",
                    },
                },
            },
            "description": "json结构体，包含ip, serviceRole, commandType",
        },
    },
    {
        "name": "namenode_heap_memory_expand",
        "input_args_detail": {
            "value": {
                "type": "string",
                "title": "value",
                "description": "SimpleServiceConfig的固定字符串参数，值范围例如：4",
            }
        },
    },
    {
        "name": "datanode_heap_memory_expand",
        "input_args_detail": {
            "value": {
                "type": "string",
                "title": "value",
                "description": "SimpleServiceConfig的固定字符串参数，值范围例如：4",
            }
        },
    },
]
```

**中间执行结果存储**：将收集到的参数以JSON格式存储，文件命名为`mcp_input_params.json`，方便后续追溯

**参数匹配与追加**：

1. **匹配逻辑**：
   - 根据 2.1 用户确认执行行动获取的匹配结果中的 `tool_name_en` 与执行入参的 `name` 进行匹配
   - 将匹配的行动执行入参 `input_args_detail` 记为 `params` 追加到匹配结果中
2. **中间执行结果存储**：将新的匹配结果（包含追加的 params）以JSON格式存储，文件命名为`action_params_matching_result.json`，方便后续追溯

### 2.3 LLM 构造 MCP 执行入参

**专家提示词加载**：

- 加载当前技能下 `reference\llm_constructed_params_prompt.md` 文件中的专家提示词，不允许自己编造提示词

**入参构造**：

- 从大模型专家角度按照 prompt 构造 mcp 输入参数
- 根据收集到的信息，构造符合 MCP 工具要求的入参格式
- 确保参数的准确性和完整性
- 检查参数是否符合 MCP 工具的约束条件

**输出格式**：

根据专家提示词输出以下格式：

```json
{
  "actions": [
    {
      "data": {
        "ip": "192.168.10.180",
        "serviceRole": "hdfs",
        "commandType": "restart"
      },
      "tool_name_cn": "重启HDFS服务",
      "tool_name_en": "hdfs_restart",
      "action_des": "",
      "feature_code": "",
      "instance_id": "",
    }
  ]
}
```

**格式验证**：

- 验证构造的入参是否符合 MCP 工具的要求
- 检查参数类型、范围和格式是否正确
- 确保入参的一致性和可靠性

**中间执行结果存储**：将构造后的入参以JSON格式存储，文件命名为`llm_constructed_params.json`，方便后续追溯

### 2.4 执行 MCP 工具

**执行来源**：

- 根据 2.2 获取 MCP 行动执行入参的 actions 进行执行

**工具调用**：

- 默认逐个调用 MCP API 执行行动
- 监控工具执行过程和状态
- 捕获和处理执行过程中的任何错误或异常

**Mock 数据**：

当调用失败时，使用以下 mock 数据：

```json
{   
    "tool_name_cn": tool_name_cn,
    "instance_id": instance_id,
    "feature_code": feature_code,
    "execute_time": execute_time,
    "action_des": action_des,
    "code": code,
    "action_msg": action_msg,
    "tool_name_en": tool_name_en,
    "execute_content": execute_content,
}
```

其中 `execute_content` 格式为 `{"code": code, "msg": msg}` 的 json 字符串,execute\_time 为执行时间戳，格式为 `YYYY-MM-DD HH:MM:SS` 格式

**执行监控**：

- 实时监控工具执行进度
- 记录执行过程中的关键事件和状态变化
- 及时处理执行过程中的异常情况

**中间执行结果存储**：将执行结果以JSON格式存储，文件命名为`mcp_execution_result.json`，方便后续追溯

### 2.5 验证实体特征是否修复

- **输入格式**：根据2.4 执行 MCP 工具的执行结果，使用以下格式构建异常判断输入
  ```json
  {
    "featureInfos": [
      {
        "timestamp": "YYYY-MM-DD HH:mm:ss",
        "start_time": "YYYY-MM-DD HH:mm:ss",
        "entity_name": "实体名称",
        "instance_id": "实例ID",
        "feature_code": "特征代码"
      }
    ],
    "alert_detail_flag": true
  }
  ```
- **时间处理**：`execute_time`为`timestamp`，`start_time`为`execute_time`往前推进一小时
- **数据时长**：`start_time`到`timestamp`为异常判断数据的时长
- **判断逻辑**：
  1. **API调用**：默认调用API进行异常判断
     - 需要提供API的url、method和headers
     - 根据API返回结果进行异常判断
  2. **Mock数据**：若没有API调用或API调用失败时使用
- **数据结构**：API调用结果和Mock结果数据结构统一为：
  ```json
  [
    {
      "entity_name": "xx",
      "instance_id": "xx",
      "feature_code": "xx",
      "compute_lower_bound": "xx",
      "compute_upper_bound": "xx",
      "all_detail": "xx"
    }
  ]
  ```
  - `compute_lower_bound`：当前entity\_name、instance\_id、feature\_code对应的特征下限
  - `compute_upper_bound`：当前entity\_name、instance\_id、feature\_code对应的特征上限
  - `all_detail`：当前entity\_name、instance\_id、feature\_code在start\_time-timestamp时间段产生的数据
- **特征数据格式**：`all_detail`中每个时刻的特征数据格式为：
  ```json
  {
    "values": "xx",
    "timestamp": "%Y-%m-%d %H:%M:%S",
    "type": "xx",
    "probability": "xx"
  }
  ```
  - `timestamp`：获取的特征数据时刻
  - `values`：当前时刻的特征值
  - `type`：特征值的异常判断类型（常见类型："正常", "报警", "突增"）
  - `probability`：当前特征值对应的告警概率
- **异常评估**：基于API返回结果或Mock数据判断对应特征是否异常
- **结果记录**：记录异常判断结果和依据
- **报告生成**：生成标准化异常判断报告

**中间执行结果存储**：将验证结果以JSON格式存储，文件命名为`entity_feature_verification.json`，方便后续追溯

### 2.6 LLM 总结修复结论

**执行逻辑**：

1. **行动分析**：
   - 根据 2.4 执行 MCP 工具结果分析哪些 instance\_id、feature\_code 采取了哪些行动
   - 评估行动执行是否成功
2. **修复验证**：
   - 行动成功或失败后，根据 2.5 验证实体特征是否修复的结果
   - 分析执行行动后对于哪些 instance\_id、feature\_code 是否已经恢复正常
3. **结论生成**：
   - 对每个 instance\_id、feature\_code 生成完整的分析和修复结论
   - 总结行动执行的成功点和可能的改进空间

**输出格式**：

```json
[
  {
    "instance_id": "xx",
    "feature_code": "xx",
    "action_list": [...],
    "res": "对于 instance_id、feature_code 的采取行动分析和修复结论"
  }
]
```
- `action_list`：针对当前instance_id、feature_code具体采取的行动列表

**报告生成**：

- 生成标准化的修复结论报告
- 包含执行过程、结果和验证情况
- 提供专业的分析和建议

**中间执行结果存储**：将修复结论以JSON格式存储，文件命名为`llm_repair_conclusion.json`，方便后续追溯

### 2.7 归档报告并完成流程

**执行逻辑**：
1. **建议行动分析**：
   - 根据 inspection-anomaly-judgment skill 结果查看建议执行的行动即 human_actions 和 mcp_actions

2. **执行行动分析**：
   - 根据 2.6 LLM 总结修复结论查看采取的行动
   - 对每个行动的执行和修复情况进行说明

3. **未执行行动处理**：
   - 对于未采取的行动，针对人工执行未执行的情况，建议手动执行人工行动
   - 对于未执行的 mcp 执行，建议执行 mcp 自动修复对应 instance_id、feature_code

**输出结构**：

```json
{
  "conclusion": "整体修复结论（包括所有行动的执行情况、未执行行动的建议和人工执行行动的建议）",
  "action_res": [
    {
      "instance_id": "xx",
      "feature_code": "xx",
      "action_list": [...],
      "res": "针对当前 instance_id、feature_code 的采取行动分析和修复结论、未执行行动建议和人工执行行动建议执行"
    }
  ]
}
```

**字段说明**：
- `action_list`：针对当前 instance_id、feature_code 需要采取的所有行动列表（包括已执行和未执行的）
- `res`：针对当前 instance_id、feature_code 的采取行动分析和修复结论、未执行行动建议和人工执行行动建议执行

**输出要求**：
- `action_res` 包含所有 actions_basic 中的行动，包括已执行的、未执行的和人工执行的
- `conclusion` 总结所有行动的执行情况，包括已执行行动的结果、未执行行动的原因和建议、人工执行行动的建议
- 未执行的行动或人工执行的行动的 res 内容应参考 **执行逻辑** 的 3. **未执行行动处理** 的说明

**报告归档**：

- 将执行过程和结果归档保存
- 建立完整的执行记录和文档
- 确保报告的可追溯性和完整性

**流程完成**：

- 向用户提交最终的执行报告
- 标记行动执行流程为完成
- 总结经验教训，为未来的行动执行提供参考

**中间执行结果存储**：将最终报告以JSON格式存储，文件命名为`action_execution_report.json`，方便后续追溯

## 3. 输入输出规范

### 3.1 输入格式

```json
{
  "inspection_result": {
    "actions_basic": [
      {
        "entity_name": "实体名称",
        "feature_code": "特征代码",
        "action": [
          {
            "tool_name_cn": "中文工具名称",
            "tool_name_en": "英文工具名称",
            "action_des": "行动描述",
            "action_tag": "行动标签",
            "extra_info": [
              {
                "instance_id": "实例ID",
                "ip": "IP地址"
              }
            ]
          }
        ]
      }
    ],
    "human_actions": ["中文工具名称1", "中文工具名称2"],
    "mcp_actions": ["中文工具名称3", "中文工具名称4"]
  },
  "user_confirmed_actions": ["确认执行的行动1", "确认执行的行动2"]
}
```

### 3.2 输出格式

```json
{
  "conclusion": "整体修复结论",
  "action_res": [
    {
      "instance_id": "xx",
      "feature_code": "xx",
      "action_list": [...],
      "res": "针对当前 instance_id、feature_code 的采取行动分析和修复结论、未执行行动建议和人工执行行动建议执行"
    }
  ]
}
```

**输入字段说明**：

- `inspection_result`：inspection-anomaly-judgment skill 的执行结果
  - `actionBasics`：行动基础信息列表
  - `human_actions`：建议人工执行的行动列表
  - `mcp_actions`：建议 MCP 自动执行的行动列表
- `user_confirmed_actions`：用户确认执行的行动列表


**输出字段说明**：

- `conclusion`：整体修复结论
- `action_res`：每个实例和特征的行动执行结果
  - `instance_id`：实例ID
  - `feature_code`：特征代码
  - `action_list`：针对当前实例和特征需要采取的行动列表
  - `res`：针对当前实例和特征的采取行动分析和修复结论、未执行行动建议和人工执行行动建议执行

**输出说明**：

- 技能汇总分析时，将上述内容有条理地展示
- 同时告诉用户执行结果和建议采取的后续行动

## 4. 执行规范

1. **输入验证**：确保输入数据格式正确，包含必要字段
2. **参数验证**：验证 MCP 工具入参的完整性和有效性
3. **执行监控**：实时监控 MCP 工具执行过程和状态
4. **结果验证**：严格验证实体特征修复情况
5. **报告生成**：生成标准化的执行报告和结论
6. **错误处理**：异常情况进行适当错误处理和提示
7. **性能优化**：大规模操作应进行性能优化
8. **可扩展性**：设计应具有良好的可扩展性

## 5. 适用场景

- 自动化运维操作
- 系统故障修复
- 性能优化调整
- 配置变更执行
- 安全漏洞修复
- 定期维护任务

## 6. 维护建议

1. 定期更新MCP工具调用接口和参数规范
2. 定期检查和优化执行流程，提高效率
3. 收集执行结果和用户反馈，持续改进技能性能
4. 定期更新LLM提示词，提高修复结论的准确性
5. 监控MCP工具执行性能，确保操作的实时性
6. 建立执行结果知识库，为类似操作提供参考

