### 发布作业
* 请求地址: http://app_domain/homework/create  
* 请求方法: POST  
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>类型</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>access_token</td>
    <td>是</td>
    <td>int</td>
    <td>访问令牌</td>
  </tr>
  <tr>
    <td>course</td>
    <td>是</td>
    <td>string</td>
    <td>科目名</td>
  </tr>
  <tr>
    <td>date</td>
    <td>是</td>
    <td>string</td>
    <td>作业日期</td>
  </tr>
  <tr>
    <td>content</td>
    <td>是</td>
    <td>string</td>
    <td>作业内容</td>
  </tr>
</table>  

* 返回数据:
<table>
  <tr>
    <th>参数</th>
    <th>类型</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>result</td>
    <td>bool</td>
    <td>结果（成功/失败）</td>
  </tr>
  <tr>
    <td>error_code</td>
    <td>int</td>
    <td>错误码（说明具体失败原因）</td>
  </tr>
  <tr>
    <td>homework_id</td>
    <td>int</td>
    <td>作业ID</td>
  </tr>
</table>  

### 获取作业列表
* 请求地址: http://app_domain/homework/list  
* 请求方法: GET  
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>类型</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>access_token</td>
    <td>是</td>
    <td>int</td>
    <td>访问令牌</td>
  </tr>
  <tr>
    <td>max_item_number</td>
    <td>否</td>
    <td>int</td>
    <td>每次返回的最大作业数量（默认为10）</td>
  </tr>
</table>  

* 返回数据:
<table>
  <tr>
    <th>参数</th>
    <th>类型</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>result</td>
    <td>bool</td>
    <td>结果（成功/失败）</td>
  </tr>
  <tr>
    <td>error_code</td>
    <td>int</td>
    <td>错误码（说明具体失败原因）</td>
  </tr>
  <tr>
    <td>homework_list</td>
    <td>list</td>
    <td>作业列表</td>
  </tr>
</table>  

### 查看作业
* 请求地址: http://app_domain/homework/show  
* 请求方法: GET  
* 请求参数:
<table>
  <tr>
    <th>参数</th>
    <th>是否必填</th>
    <th>类型</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>access_token</td>
    <td>是</td>
    <td>int</td>
    <td>访问令牌</td>
  </tr>
  <tr>
    <td>homework_id</td>
    <td>是</td>
    <td>int</td>
    <td>作业ID</td>
  </tr>
</table>  

* 返回数据:
<table>
  <tr>
    <th>参数</th>
    <th>类型</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>result</td>
    <td>bool</td>
    <td>结果（成功/失败）</td>
  </tr>
  <tr>
    <td>error_code</td>
    <td>int</td>
    <td>错误码（说明具体失败原因）</td>
  </tr>
  <tr>
    <td>title</td>
    <td>是</td>
    <td>string</td>
    <td>作业标题</td>
  </tr>
  <tr>
    <td>date</td>
    <td>是</td>
    <td>string</td>
    <td>发布时间</td>
  </tr>
  <tr>
    <td>course</td>
    <td>是</td>
    <td>string</td>
    <td>科目名</td>
  </tr>
  <tr>
    <td>content</td>
    <td>是</td>
    <td>string</td>
    <td>作业内容</td>
  </tr>
</table>  