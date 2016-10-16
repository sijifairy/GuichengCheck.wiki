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

### GetCheckTypeDaily  (GetCheckTypeMonthly)
> get daily(monthly) check type according to region id.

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

### GetCheckSpecDaily  (GetCheckSpecMonthly)
> get daily(monthly) check specific according to region id and check type id.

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
        "CheckSpecNo":"001",                             <strong>No.</strong>
        "CheckSpecDetail":"1、一类道路保洁时间从4:00—21:00，共17小时，要求4:00—7:30全面大扫一次，13:30—17:00全面大扫一次，不得漏扫，其余时间巡回保洁",                                     
        "DeductAmountLow":"200",
        "DeductAmountHigh":"200"
    }
]
</code></pre>

### UploadPic
> copied from ningbo inspection interface

<pre><code>
{
    "Type":"png",
    "Buffer":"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"
}
</code></pre>

<pre><code>
{
    "Result":"1",
    "Info":"~\UploadFile\20161016\201610162342437016.png"
}
</code></pre>


