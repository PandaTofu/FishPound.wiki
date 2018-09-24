### 新建班级
* 请求地址: http://app_domain/class/add 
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
* 请求地址: http://app_domain/class/invitation_code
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

### 申请加入某班级
* 请求地址: http://app_domain/class/join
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
    <td>invitation_code</td>
    <td>是</td>
    <td>int</td>
    <td>邀请码</td>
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
    <td>班级ID</td>
  </tr>
</table>  

### 获取班级列表
* 请求地址: http://app_domain/class/list  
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