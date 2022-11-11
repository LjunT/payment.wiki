# 使用文档
`本项目由个人兴趣创建，目前或许有许多bug，未进行完全测试，也欢迎大家参与贡献，集成更多的支付方式`

目前已集成：
* 微信支付v2版本
* 微信支付v3版本

## 使用方式：

### 加入gav坐标



    <dependency>
        <groupId>cn.qmso</groupId>
        <artifactId>payment-spring-boot-starter</artifactId>
        <version>1.0.1</version>
    </dependency>

# 使用文档
#### [微信支付v2版本使用文档](https://github.com/LjunT/payment/wiki/%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98v2%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)
#### [微信付款v2版本使用文档](https://github.com/LjunT/payment/wiki/%E5%BE%AE%E4%BF%A1%E4%BB%98%E6%AC%BEv2%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)
#### [微信支付v3版本使用文档](https://github.com/LjunT/payment/wiki/%E5%BE%AE%E4%BF%A1%E6%94%AF%E4%BB%98v3%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3)

## 微信支付v2接口使用：

### 在yml配置文件中配置商户号信息：
    payment:
      wxpay:
        v2:
          #微信商户号绑定的appid
          appid: xxxx
          #商户号
          mch-id: xxxxxx
          #32位秘钥
          key: JFOIADHFQOJQIOFWQXQSFD486F5FGQWD
          #API证书路径
          cert-path: C:/Users/xxx/Desktop/xxx/apiclient_cert.p12

### 在使用微信支付位置导入bean
      @Autowired
      private WxPayV2 wxPayV2;

## 微信支付方法：
### placeOrder 微信下单
    placeOrder(PlaceOrderBo placeOrderBo, SceneInfo sceneInfo)
PlaceOrderBo  SceneInfo 字段内容同微信支付API字段

[微信v2支付统一下单接口](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_1)

### wxTuneUp 调起支付
    wxTuneUp(String prepayId)
prepayId 微信下单后支付标识

[微信调起支付接口](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=7_7&index=6)

### notify 异步回调
    notify(HttpServletRequest request, HttpServletResponse response)
request：回调请求信息
response：回调响应信息

[微信支付结果通知](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_7&index=8)

### selectOrder 查询订单
    selectOrder(SelectOrderBo selectOrderBo)
selectOrderBo：查询订单参数 同微信查询订单参数

[查询订单](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_2)

### closeOrder 关闭订单
    closeOrder(CloseOrderBo closeOrderBo)
closeOrderBo：关闭订单参数 同微信关闭订单参数

[关闭订单](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_3)

### refundOrder 申请退款
    refundOrder(RefundOrderBo refundOrderBo)
refundOrderBo：申请退款参数 同微信申请退款参数

[申请退款](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_4)

### selectRefundOrder查询退款订单
    selectRefundOrder(SelectRefundOrderBo selectRefundOrderBo)
selectRefundOrderBo：查询退款订单参数 同微信查询退款订单参数

[查询退款](https://pay.weixin.qq.com/wiki/doc/api/jsapi.php?chapter=9_5)

## 微信付款v2版本使用：

### 在yml配置文件中配置商户号信息：
     payment:
       wxpay:
         v2:
           #微信商户号绑定的appid
           appid: xxxx
           #商户号
           mch-id: xxxxxx
           #32位秘钥
           key: JFOIADHFQOJQIOFWQXQSFD486F5FGQWD
           #API证书路径
           cert-path: C:/Users/xxx/Desktop/xxx/apiclient_cert.p12

### 在使用微信付款的地方注入bean
     @Autowired
     private WxTransferV2 wxTransferV2;

### 微信付款方法
#### 企业付款到零钱
     transfer(TransferPersonalBo transferPersonalBo)
TransferPersonalBo：微信付款到个人参数

[企业付款到零钱](https://pay.weixin.qq.com/wiki/doc/api/tools/mch_pay.php?chapter=14_2)
#### 查询企业付款到零钱订单
     selectTransfer(String partnerTradeNo)
partnerTradeNo：付款订单号

[企业付款到零钱查询](https://pay.weixin.qq.com/wiki/doc/api/tools/mch_pay.php?chapter=14_3)

## 微信支付v3版本使用：

### 在yml中配置如下信息：
    payment:
      wxpay:
        v3:
          #微信appid
          appid: wxxxxxxxx
          #商户号
          mch-id: 123456789
          #v3 32位秘钥
          key: ASUHFAGK456YU461C5
          #API证书编号
          serial-no: 1S564GS54DS1GS56
          #pem证书私钥地址
          private-key-path: C:/cert/apiclient_key.pem

### 在使用微信支付位置注入bean
     @Autowired
     private WxPayV3 wxPayV3;

### 方法：
#### 下单
     v3PayGet(String url, WxPayRequestBo wxPayRequestBo)
  url:  WxPayV3Content类中各种支付方式路径  如JSAPI支付:  WxPayV3Content.V3_JSAPI_PAY_URL

WxPayRequestBo：同微信下单参数

[JSAPI下单](https://pay.weixin.qq.com/wiki/doc/apiv3/apis/chapter3_1_1.shtml)

#### 调起支付
     wxTuneUp(String prepayId)
prepayId： 微信下单成功后返回的支付标识

[JSAPI调起支付](https://pay.weixin.qq.com/wiki/doc/apiv3/apis/chapter3_1_4.shtml)

#### 支付回调处理
     notify(HttpServletRequest request, HttpServletResponse response)
request： 微信请求request

response： 微信请求response

[支付结果通知](https://pay.weixin.qq.com/wiki/doc/apiv3/apis/chapter3_1_5.shtml)

#### 查询订单
     selectOrder(String transactionId,String out_trade_no)
transactionId： 微信流水号

out_trade_no： 商户订单号

[查询订单](https://pay.weixin.qq.com/wiki/doc/apiv3/apis/chapter3_1_2.shtml)

#### 关闭订单
     closeOrder(String out_trade_no)
out_trade_no： 商户订单号

[关闭订单](https://pay.weixin.qq.com/wiki/doc/apiv3/apis/chapter3_1_3.shtml)

#### 订单退款
      refundOrder(RefundBo refundBo)
RefundBo：微信退款参数

[申请退款](https://pay.weixin.qq.com/wiki/doc/apiv3/apis/chapter3_2_9.shtml)

#### 退款回调
     refundOrderNotify(HttpServletRequest request, HttpServletResponse response)
request： 微信回调request

response： 微信回调response

[退款结果通知](https://pay.weixin.qq.com/wiki/doc/apiv3/apis/chapter3_1_11.shtml)

#### 查询订单退款信息
     selectRefundOrder(String out_refund_no)
out_refund_no： 商户订单号

[查询退款订单](https://pay.weixin.qq.com/wiki/doc/apiv3/apis/chapter3_1_10.shtml)

#### 申请交易账单
     applyTransactionBill(TradebillBo tradebillBo)
TradebillBo： 申请交易账单参数

[申请交易账单](https://pay.weixin.qq.com/wiki/doc/apiv3/apis/chapter3_1_6.shtml)

#### 申请资金账单
     applyFundBill(FundflowbillBo fundflowbillBo)
FundflowbillBo： 申请资金账单参数

[申请资金账单](https://pay.weixin.qq.com/wiki/doc/apiv3/apis/chapter3_1_7.shtml)

