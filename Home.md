# 接口平台_API
---
## 目录
---
1. [更新记录](#1)
2. [概要说明](#2)
3. [获取产品](#3)
4. [产品变更推送](#4)
5. [下单](#5)
6. [退票申请](#6)
7. [退票推送](#7)
8. [订单查询](#8)
9. [转发](#9)
10. [验票推送](#10)
11. [获取景区](#11) (接入方不用实现此接口)
12. [状态码信息](#12)

---

## 1.更新记录  <a name="1"/>
| 版本号   | 修改人   |  备注         |
| -------- | -----   |   -----       |
| v1.0     | 小郭    |   第一次提交  |

## 2.概要说明 <a name="2"/>
* 本文档为大东接口平台对接文档
* 采用http post进行数据交换
* 编码方式：UTF-8
* 传参形式为xml的字符串(xml为参数名，参数值为xml格式的字符串,要对参数值进行url编码)
* 接口的验签规则:   
  requet请求用base64(md5(sequence序列号+agentCode机构号+key+加密前的body))，   
  response响应用base64(md5(sequence序列号+statusCode状态码+key+加密前的body))，   
  md5("1") => [-60, -54, 66, 56, -96, -71, 35, -126, 13, -52, 80, -102, 111, 117, -124, -101]   
  base64(md5("1")) => xMpCOKC5I4INzFCab3WEmw==   
  所有body加密用base64(3des(消息体))   
  eg:用key=14365032155529fwx5vbhu4m对data=“1”加密结果为：seQeoBKjmfQ=           
* 里面涉及到的时间格式均为：yyyy-MM-dd HH:mm:ss   
* 测试环境地址(适用接口3、5、6、8、9)：http://118.244.10.56:8080/InterTicket/interfaceAction   
  测试环境地址(适用接口4、7、10)：http://118.244.10.56:8080/InterTicket/pushBySupplyAction   

---

## 3.获取产品 <a name="3"/>
输入参数：

```
<?xml version="1.0" encoding="UTF-8"?>
<request>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <agentCode>商户编码或机构号</agentCode>
        <interfaceCode>被调用方</interfaceCode>
        <method>getProduct</method>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体   
    </body>
</request>
```
> version：版本号，目前暂定为1.0   
> sequence：消息序列号，每个请求都不相同   
> agentCode：商户编号，由我方提供给调用方一个固定值   
> interfaceCode：被调用方，由我方提给给调用方   
> method：调用方法，调用哪个接口的标示       
> sign：消息签名，验签使用   


输入参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <productId>产品id</productId>
    <currentPage>当前页</currentPage>
</body>
```
> productId：产品编号(选填，以逗号分隔的字符串)，例如：获取产品编号为1和2的产品：1,2     
> currentPage：当前页（必填，为空时，默认获取第一页的产品）   

输出参数：   
```
<?xml version="1.0" encoding="UTF-8"?>
<response>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <statusCode>状态码</statusCode>
        <message>码描述</message>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体內容
    </body>
</response>
```
> version：版本号，目前暂定为1.0   
> sequence：原请求序列号   
> statusCode：状态码，具体每个状态码的含义，请查询状态码表   
> message：码描述，对该状态码的描述   
> sign：消息签名   


输出参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <currentPage>当前页（从1开始）</currentPage>
    <pageSize>每页记录条数</pageSize>
    <totalCounts>总条数</totalCounts>
    <products>
        <product>
            <productId><![CDATA[产品编号]]></productId>
            <productName><![CDATA[产品名称]]></productName>
            <price><![CDATA[产品价格]]></price>
            <beginTime><![CDATA[产品开始日期]]></beginTime>
            <endTime><![CDATA[产品结束日期]]></endTime>
            <urlImages><![CDATA[产品图片]]></urlImages>
            <memo><![CDATA[产品介绍]]></memo>
            <costContains><![CDATA[费用包含]]></costContains>
            <userInfomation><![CDATA[使用须知]]></userInfomation>
            <scenicName><![CDATA[景区名称]]></scenicName>
            <scenicAdd><![CDATA[景区地址]]></scenicAdd>
            <scenicPhone><![CDATA[景区电话]]></scenicPhone>
            <isRefund><![CDATA[是否支持退票]]></isRefund>
            <refundPay><![CDATA[退票手续费]]></refundPay>
            <refundMemo><![CDATA[退票介绍]]></refundMemo>
            <needName><![CDATA[是否需要姓名]]></needName>
            <needIdCard><![CDATA[是否需要身份证]]></needIdCard>
            <needInParkTime><![CDATA[是否需要入园时间]]></needInParkTime>
            <needReserve><![CDATA[是否需要预订]]></needReserve>
            <needPassenger><![CDATA[是否需要游客证件]]></needPassenger>
            <passengerInfoType>   
                          <![CDATA[类型（1、只需要一个游客信息，2、需要每个游客信息，3、每几张票需要一个游客信息）]]>
            </passengerInfoType>
            <passengerInfoTypeNum><![CDATA[每几个游客需要一个游客信息]]></passengerInfoTypeNum>
            <needPassengerType><![CDATA[证件类型（1、身份证2、手机号…）]]></needPassengerType>       
            <directBack><![CDATA[是否支持直接退票]]></directBack>   
            <faceValue><![CDATA[门市价]]></faceValue> 
            <webValue><![CDATA[建议销售价]]></webValue> 
        </product>
    </products>
</body>
```
> currentPage：当前页（从1开始）       
> pageSize: 每页记录条数   
> totalCounts: 总条数   

> productId：产品编号         
> productName：产品名称       
> price: 产品价格   
> beginTime: 产品开始日期   
> endTime: 产品结束日期   
> urlImages: 产品图片   
> memo: 产品介绍   
> costContains: 费用包含   
> userInfomation: 使用须知   
> scenicName: 景区名称   
> scenicAdd: 景区地址   
> scenicPhone: 景区电话   
> isRefund: 是否支持退票(1:支持,0:不支持)   
> refundPay: 退票手续费   
> refundMemo: 退票介绍   
> needName: 是否需要姓名(T:需要,F:不需要)   
> needIdCard: 是否需要身份证(T:需要,F:不需要)   
> needInParkTime: 是否需要入园时间(T:需要,F:不需要)   
> needReserve: 是否需要预订(1:需要,2:不需要)   
> needPassenger: 是否需要游客证件(1:需要,0:不需要)           
> passengerInfoType: 需要游客信息类型（1、只需要一个游客信息，2、需要每个游客信息，3、每几张票需要一个游客信息）   
> passengerInfoTypeNum: 每几个游客需要一个游客信息                 
> needPassengerType: 证件类型（1、姓名，2、电话，3、邮编，4、地址，5、身份证，6、台胞证，7、护照，8、港澳证）   
> directBack: 是否支持直接退票(T：直退，F不支持直退) 备注：不支持直退需要审核,推送审核后的退票申请结果   
> 注：正式上线后每页获取30条产品记录   

## 4.产品变更推送 <a name="4"/>
输入参数：
```
<?xml version="1.0" encoding="UTF-8"?>
<request>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <agentCode>商户编码</agentCode>
        <interfaceCode>推送方</interfaceCode>
        <method>productChange</method>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体內容
    </body>
</request>
```
输入参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <type>产品变更类型</type>
    <productsId>产品变更id字符串</productsId>
    <agentsCode>产品变更相关商户</agentsCode>
</body>
```
> type: 产品变更类型，对外提供两种类型（offline和update）,对内提供5中类型（update(一般产品属性的修改),online(上线),offline(下线),limitbuy(限购),price(价格规则变动),datetime ） 
> productsId: 变动的产品id串；如果产品变动较多，可以用all(产品较多的话用all对性能影响较多，请慎用)，例子：2037,2038,4095   
> agentsCode: 产品变动影响的商户；如果影响的商户较多，可以用all。例子：dadongceshi_2015427,yicheng_120620286

输出参数：
```
返回：success
```

---

## 5.下单 <a name="5"/>

输入参数：
```
<?xml version="1.0" encoding="UTF-8"?>
<request>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <agentCode>商户编码或机构号</agentCode>
        <interfaceCode>被调用方</interfaceCode>
        <method>placeOrder</method>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体內容
    </body>
</request>
```
输入参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <orderCode>分销商订单号</orderCode>
    <supplyProductId>供应商产品Id</supplyProductId>
    <number>购买数量</number>
    <phone>手机号</phone>   
    <sendMessage>是否发送短信</sendMessage>   
    <unitPrice>单价</unitPrice>   
    <checkSalesType>核销类型(一码一验,一码多验)</checkSalesType>
    <linkMan>
        <linkName>姓名</linkName>
        <linkIdCard>身份证</linkIdCard>
    </linkMan>
    <visitTime>入园日期</visitTime>
    <startTime>产品开始日期</startTime>
    <endTime>产品结束日期</endTime>
    <playMans>
        <playMan>
            <playName>姓名</playName>
            <playPhone>手机号</playPhone>
            <postCode>游玩人邮编</postCode>
            <address>游玩人地址</address>
            <playIdCard>身份证 </playIdCard>
            <taiBaoCard>游玩人台胞证</taiBaoCard>
            <passport>游玩人护照</passport>
            <hkPass>游玩人港澳证</hkPass>
        </playMan>
        <playMan>
           .....
        </palyMan>
        ...
    </playMans>
    <cashBackMoney>返现金额</cashBackMoney>
    <orderStatus>订单状态（已支付，未支付）</orderStatus>
    <bankOrderId>去哪与银行订单号</bankOrderId>
    <bankSerialno>去哪与银行流水号</bankSerialno>
</body>
```
> orderCode: 分销商订单号(必填)       
> supplyProductId: 供应商产品Id(必填)       
> number: 购买数量(必填)       
> phone: 手机号(必填)         
> sendMessage: 是否发送短信（2：不发送,其他：发送）(必填)         
> unitPrice: 单价       
> checkSalesType: 核销类型(1、一码一验,2、一码多验)   

> linkName:联系人姓名   
> linkIdCard: 联系人身份证     

> visitTime: 入园日期   
> startTime: 产品有效期起始   
> endTime: 产品有效期截止   
>   
> 需要游客信息的产品时才需要下面的8个子标签，不需要游客信息直接写```<playMans></playMans>```     
> playName: 姓名   
> playPhone: 手机号   
> postCode: 游玩人邮编   
> address: 游玩人地址   
> playIdCard: 身份证   
> taiBaoCard: 游玩人台胞证   
> passport: 游玩人护照   
> hkPass: 游玩人港澳证   

> cashBackMoney: 返现金额       
> orderStatus: 订单状态（success已支付，fail未支付） *****************************   
> bankOrderId: 去哪与银行订单号   
> bankSerialno: 去哪与银行流水号   

输出参数：
```
<?xml version="1.0" encoding="UTF-8"?>
<response>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <statusCode>状态码</statusCode>
        <message>码描述</message>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体內容
    </body>
</response>
```
输出参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <orderCode>分销商请求时的订单号</orderCode>
    <resOrderCode>供销商订单号</resOrderCode>
    <codeMessage>码信息</codeMessage>
    <orderCreateTime>创建订单时间</orderCreateTime>
    <qrCodeNos>二维码地址</qrCodeNos>
</body>
```
> orderCode: 分销商请求时的订单号   
> resOrderCode: 供销商订单号   
> codeMessage: 码信息(可能为空)       
> orderCreateTime: 订单创建时间   
> qrCodeNos：二维码地址，只有景务通的产品此字段才有值   

---

## 6.退票申请 <a name="6"/>
输入参数：
```
<?xml version="1.0" encoding="UTF-8"?>
<request>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence >
        <agentCode>商户编码或机构号</agentCode >
        <interfaceCode>被调用方</interfaceCode >
        <method>refundTicket</method>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体
    </body>
</request>
```
输入参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <orderCode>分销商订单号</orderCode>
    <number>退票数量</number>   
    <refundWater>退票流水,验重使用</refundWater>       
</body>
```
> orderCode: 分销商订单号   
> number: 退票数量     
> refundWater: 退票流水,推送验重使用(不同的退票申请，退票流水要不同；同一次退票申请，退票流水要一致)       

输出参数：
```
<?xml version="1.0" encoding="UTF-8"?>
<response>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <statusCode>状态码</statusCode>
        <message>码描述</message>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体
    </body>
</response>
```
输出参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <orderCode>分销商订单号</orderCode>
    <resOrderCode>供销商订单号</resOrderCode>
    <refundWater>退票流水号</refundWater>   
    <directBack>是否直接退票</directBack>   
</body>
```
> orderCode: 分销商订单号   
> resOrderCode: 供销商订单号   
> refundWater: 退票流水号   
> directBack：T直退，F不直退   

---

## 7.退票推送 <a name="7"/>

输入参数：
```
<?xml version="1.0" encoding="UTF-8"?>
<request>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <agentCode>商户编码</agentCode>
        <interfaceCode>推送方</interfaceCode>
        <method>refundTicketPush</method>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体
    </body>
</request>
```
输入参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <orderCode>分销商订单号</orderCode>
    <resOrderCode>供销商订单号</resOrderCode>
    <refundWater>退票流水号</refundWater>
    <backNumber>退票数量</backNumber>
    <status>状态</status>
    <remember>备注</remember>
</body>
```
> orderCode: 分销商订单号   
> resOrderCode: 供销商订单号   
> refundWater: 退票流水号   
> backNumber: 退票数量   
> status: 状态 1 成功 2 失败 3 驳回   
> remember: 备注

输出参数：success(收到就返回success),如果没有收到则会标记为推送失败，而后会每隔5分钟重推一次，共重推三次

---

## 8.订单查询 <a name="8"/>
输入参数：
```
<?xml  version="1.0" encoding="UTF-8"?>
<request>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <agentCode>商户编码或机构号</agentCode>
        <interfaceCode>被调用方</interfaceCode>
        <method>queryOrder</method>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体
     </body>
</request>
```
输入参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <orderCode>分销商订单号</orderCode>
</body>
```
> orderCode: 分销商订单号

输出参数：
```
<?xml version="1.0" encoding="UTF-8"?>
<response>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <statusCode>状态码</statusCode>
        <message>码描述</message>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体
    </body>
</response>
```
输出参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <orderCode>原请求分销商订单号</orderCode>
    <productId>供应商产品id</productId>
    <productName>产品名称</productName>
    <price>产品价格</price>
    <buyCount>购买数量</buyCount>
    <backCount>退票数量</backCount>
    <useCount>使用数量</useCount>
    <residuaryCount>剩余数量</residuaryCount>
    <lockCount>锁码数量</lockCount>
    <backState>退票状态</backState>
    <code>辅码</code>
    <orderState>订单状态</orderState>
    <createTime>响应时间</createTime>
</body>
```
> orderCode: 原请求分销商订单号   
> productId: 供应商产品id   
> productName: 产品名称   
> price: 产品价格   
> buyCount: 购买数量   
> backCount: 退票数量   
> useCount: 使用数量   
> residuaryCount: 剩余数量   
> lockCount: 锁码数量   
> backState: 退票状态  0 正常 1 申请中 2驳回 3 已撤销 4部分撤销 
> code: 辅码   
> orderState: 订单状态  0、正常 1、发送失败 2、使用中 3、已使用     
> createTime: 响应时间           

---

## 9.转发 <a name="9"/>
输入参数：
```
<?xml  version="1.0" encoding="UTF-8"?>
<request>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <agentCode>商户编码或机构号</agentCode>
        <interfaceCode>被调用方</interfaceCode>
        <method>forward</method>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体
    </body>
</request>
```
输入参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <orderCode>分销商订单号</orderCode>
    <phone>转发手机号</phone>
</body>
```
> orderCode: 分销商订单号   
> phone: 转发手机号   

输出参数：
```
<?xml version="1.0" encoding="UTF-8"?>
<response>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <statusCode>状态码</statusCode>
        <message>码描述</message>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体
    </body>
</response>
```
输出参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <orderCode>原请求分销商订单号</orderCode>
    <createTime>交易时间</createTime>
</body>
```
> orderCode: 原请求分销商订单号   
> createTime: 交易时间   

---

## 10.验证推送 <a name="10"/>
输入参数：
```
<?xml  version="1.0" encoding="UTF-8"?>
<request>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <agentCode>商户编码或机构号</agentCode>
        <interfaceCode>被调用方</interfaceCode>
        <method>valTicketPush</method>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体
    </body>
</request>
```
输入参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <orderCode>分销商订单号</orderCode>
    <resOrderCode>供销商订单号</resOrderCode>
    <verifySeq>验证流水</verifySeq>
    <verifyCount>验证数量</verifyCount>
    <verifyTime>验证时间</verifyTime>
    <totalCount>总数量</totalCount>
    <residuaryCount>剩余数量</residuaryCount>
    <token></token>
    <posid></posid>
    <code></code>
    <streamId></streamId>
</body>
```
> orderCode: 分销商订单号   
> resOrderCode: 供销商订单号   
> verifySeq: 验证流水   
> verifyCount: 验证数量   
> verifyTime: 验证时间   
> totalCount: 总数量   
> residuaryCount: 剩余数量   

输出参数：success(收到就返回success),如果没有收到则会标记为推送失败，而后会每隔5分钟重推一次，共重推三次   

---   

## 11.获取景区 <a name="11"/> 
输入参数：
```
<?xml  version="1.0" encoding="UTF-8"?>
<request>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <agentCode>商户编码或机构号</agentCode>
        <interfaceCode>被调用方</interfaceCode>
        <method>forward</method>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体
    </body>
</request>
```
输入参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <scenicId>景区id</scenicId>
    <currentPage>当前页</currentPage>
</body>
```
> scenicId：景区编号(选填，以逗号分隔的字符串)，例如：获取景区编号为1和2的景区：1,2     
> currentPage：当前页（必填，为空时，默认获取第一页的景区）   

输出参数：
```
<?xml version="1.0" encoding="UTF-8"?>
<response>
    <head>
        <version>版本号</version>
        <sequence>消息序列号</sequence>
        <statusCode>状态码</statusCode>
        <message>码描述</message>
        <sign>消息签名</sign>
    </head>
    <body>
        加密后的消息体
    </body>
</response>
```
输出参数消息体内容：
```
<?xml version="1.0" encoding="UTF-8"?>
<body>
    <currentPage>当前页</currentPage>
    <pageSize>每页大小</pageSize>
    <totalCounts>总条数</totalCounts>
    <scenicIds>
        <scenicId>
            <scenicCode>景区编号</scenicCode>
            <scenicName>景区名称</scenicName>
            <city>城市</city>
            <address>地址</address>
            <phone>联系电话</phone>
            <longitude>景区地理经度</longitude>
            <latitude>景区地理纬度</latitude>
            <img>图片地址</img>
            <description>景区描述</description>
        </scenicId>
    </scenicIds>
</body>
```
> currentPage: 当前页       
> pageSize: 每页大小       
> totalCounts: 总条数   
> scenicCode: 景区编号   
> scenicName: 景区名称   
> city: 城市   
> address: 地址   
> phone: 联系电话   
> longitude: 景区地理经度   
> latitude: 景区地理纬度   
> img: 图片地址   
> description: 景区描述   

---
## 12.状态码信息 <a name="12"/> 

| 状态码|含义|
|-------|---|
|1000|请求成功|
|100|请求失败|
|-1000|报文解析异常|
|10001|报文验签失败|
|10002|代理商编码或被调用方为空|
|10003|代理商编码或被调用方无效|
|10004|调用方法未知|
|10005|连接失败|   
|10006|该产品不支持部分退票|       
|3001|重复下单(订单状态不是success)|
|3002|重复下单(唯一索引约束)|
|3003|购买数量格式有误|
