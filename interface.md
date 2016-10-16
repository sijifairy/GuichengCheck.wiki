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
    "HasDailyPermission": true,          <strong>has permission of daily check</strong>
    "HasMonthlyPermission": true         <strong>has permission of monthly check</strong>
}
</code></pre>

* GetCheckRegionsByAccount

Input:
<pre><code>
{"AccountName":"admin"}
</code></pre>

Output:
<pre><code>
[                                      <strong>json array</strong>
    {
        "ID":"1",
        "RegionName":"quyu1",          <strong>RegionName</strong>
        "RegionLevel":"",
        "RegionCode":"001",
        "Longitude":"116.457856",
        "Latitude":"39.851592",
        "Longitude_Baidu":"116.464400",
        "Latitude_Baidu":"39.857250",
        "GPSPoints":"39.945670,116.344300;39.941370,116.466300;39.840290,116.350000;39.883570,116.285700",
        "GPSPoints_Baidu":"39.9513,116.3509;39.9471,116.4728;39.8461,116.3566;39.8899,116.2921",
        "IsValid":"True",
        "Memo":"",
        "IconUrl":"../Images/Facility/marker_yellow.png",
        "PhotoUrl":"../Images/Facility/marker_blue.png",
        "Area":"",
        "TransferNum":"",
        "CarNum":"",
        "EstablishTime":"",
        "MainStaffNum":"",
        "SuppStaffNum":"",
        "StrokeColor":"",
        "FillColor":"",
        "VisibleMapLevel":"2",
        "DepartmentID":"",
        "DepartmenName":"",
        "DepartmentContact":"",
        "DepartmentPhone":"",
        "DutyStart":"",
        "DutyEnd":"",
        "AccountID":"1",
        "AccountName":"admin"
    }
]
</code></pre>


