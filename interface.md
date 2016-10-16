# 环卫服务检查考核及质量验收系统(桂城)接口  

> 接口地址 http://***/Data.asmx/MethodName?para=**

> 例如    http://localhost:41200/Data.asmx/Login?para={"AccountName":"admin","Password":"12345"}

### Login

<pre><code>
{"AccountName":"admin","Password":"12345"}
</code></pre>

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

### GetCheckRegionsByAccount

<pre><code>
{"AccountName":"admin"}
</code></pre>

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

### GetCheckTypeDaily
> get daily check type according to region id.
<pre><code>
{"RegionID":"1"}
</code></pre>

<pre><code>
[                                      <strong>json array</strong>
    {
        "ID":"1",
        "RegionID":"1",
        "RegionName":"quyu1",
        "TypeNo":"1",                  <strong>TypeNo</strong>
        "TypeName":"公厕保洁"           <strong>TypeName</strong>
    }
]
</code></pre>

### GetCheckSpecDaily
> get check specific according to region id and check type id.
<pre><code>
{"RegionID":"1","CheckTypeID":"1"}
</code></pre>

<pre><code>
[
    {
        "ID":"1",
        "RegionID":"1",
        "RegionName":"quyu1",
        "CheckTypeID":"1",
        "CheckTypeNo":"1",
        "CheckTypeName":"（一）人力清扫及保洁",
        "CheckSpecNo":"001",                                         <strong>No.</strong>
        "CheckSpecDetail":"1、一类道路保洁时间从4:00—21:00，共17小时，要求4:00—7:30全面大扫一次，13:30—17:00全面大扫一次，不得漏扫，其余时间巡回保洁",                                                 <strong>Description</strong>
        "DeductAmountLow":"200",
        "DeductAmountHigh":"200"
    }
]
</code></pre>


