## 环卫服务检查考核及质量验收系统(桂城)接口  

接口地址 http://***/Data.asmx/MethodName?para=**

例如    http://localhost:41200/Data.asmx/Login?para={"AccountName":"admin","Password":"12345"}

* Login

Input:
<pre><code>
{"AccountName":"admin","Password":"12345"}
</code></pre>

Output:
<pre><code>
{
    "Result": "1",
    "SessionID": "aohnjpp4340qndghwifpqwmz",
    "AccountName": "1",
    "UserName": "系统管理员",
    "UserType": "市处",
    "ErrorInfo": "",
    "Data": "",
    "HasDailyPermission": true,          <strong>日报权限</strong>
    "HasMonthlyPermission": true         <strong>月报权限</strong>
}
</code></pre>

* GetCheckRegionsByAccount


