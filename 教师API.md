### 获取通知列表
* 请求地址: http://app_domain/v1.0/teacher/notif_list  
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
    <td>每次返回的最大通知数量（默认为10）</td>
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
    <td>notif_list</td>
    <td>list</td>
    <td>通知列表（通知格式待定）</td>
  </tr>
</table>  

### 发布通知
* 请求地址: http://app_domain/v1.0/teacher/create_notif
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
    <td>title</td>
    <td>是</td>
    <td>string</td>
    <td>消息标题</td>
  </tr>
  <tr>
    <td>date</td>
    <td>是</td>
    <td>string</td>
    <td>发布消息时间</td>
  </tr>
  <tr>
    <td>content</td>
    <td>是</td>
    <td>string</td>
    <td>消息内容</td>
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
    <td>notif_list</td>
    <td>list</td>
    <td>通知列表（通知格式待定）</td>
  </tr>
</table>  

### 获取作业列表
* 请求地址: http://app_domain/v1.0/teacher/homework_list  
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

### 发布作业列
* 请求地址: http://app_domain/v1.0/teacher/create_homework  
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

### 获取班级列表
* 请求地址: http://app_domain/v1.0/teacher/class_list  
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
    <td>每次返回的最大班级数量（默认为10）</td>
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
    <td>class_list</td>
    <td>list</td>
    <td>班级列表（班级格式待定）</td>
  </tr>
</table>  

### 新建班级
* 请求地址: http://app_domain/v1.0/teacher/add_class 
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
    <td>class_name</td>
    <td>是</td>
    <td>string</td>
    <td>班级名字</td>
  </tr>
  <tr>
    <td>enroll_year</td>
    <td>是</td>
    <td>int</td>
    <td>入学年份（第几届）</td>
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
    <td>class_id</td>
    <td>int</td>
    <td>班级ID（用以在数据库中唯一识别的ID）</td>
  </tr>
</table>  

### 生成邀请码
* 请求地址: http://app_domain/v1.0/teacher/invitation_code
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
    <td>class_id</td>
    <td>是</td>
    <td>int</td>
    <td>班级ID</td>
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
    <td>invitation_code</td>
    <td>int</td>
    <td>邀请码</td>
  </tr>
</table>  