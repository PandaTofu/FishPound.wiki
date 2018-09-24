### 获取学校列表
* 请求地址: http://app_domain/v1.0/school/school_list  
* 请求方法: GET  
* 请求参数: 无  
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
    <td>school_list</td>
    <td>list</td>
    <td>学校列表</td>
  </tr>
</table>  

### 注册账户
* 请求地址: http://app_domain/v1.0/user/sign_up  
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
    <td>phone_number</td>
    <td>是</td>
    <td>int</td>
    <td>用户手机号</td>
  </tr>
  <tr>
    <td>verification_code</td>
    <td>是</td>
    <td>string</td>
    <td>手机验证码</td>
  </tr>
  <tr>
    <td>password</td>
    <td>是</td>
    <td>string</td>
    <td>密码</td>
  </tr>
  <tr>
    <td>account_type</td>
    <td>是</td>
    <td>int</td>
    <td>账户类型（老师/家长）</td>
  </tr>
  <tr>
    <td>school_id</td>
    <td>否</td>
    <td>int</td>
    <td>学校ID</td>
  </tr>
  <tr>
    <td>teacher_id</td>
    <td>否</td>
    <td>int</td>
    <td>教师编号(如果是教师类型，则必填)</td>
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
</table>  

### 登录账户
* 请求地址: http://app_domain/v1.0/user/sign_in  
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
    <td>phone_number</td>
    <td>是</td>
    <td>int</td>
    <td>用户手机号</td>
  </tr>
  <tr>
    <td>password</td>
    <td>是</td>
    <td>string</td>
    <td>密码</td>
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
    <td>type</td>
    <td>int</td>
    <td>账户类型</td>
  </tr>
  <tr>
    <td>access_token</td>
    <td>int</td>
    <td>访问令牌</td>
  </tr>
</table>  