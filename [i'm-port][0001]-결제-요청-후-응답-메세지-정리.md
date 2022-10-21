# 요청 취소

다음과 같이 결제 시도

```javascript
imp.request_pay(
        {
          // param
          pg: "danal_tpay",
          pay_method: "card",
          merchant_uid,
          name: order.product.name,
          amount: 3000,
          buyer_email: "gildong@gmail.com",
          buyer_name: "홍길동",
          buyer_tel: "010-4242-4242",
          buyer_addr: "서울특별시 강남구 신사동",
          buyer_postcode: "01181",
        }
```
## 1.1. 결제 성공 후

```
apply_num: "65279019"
bank_name: null
buyer_addr: "서울특별시 강남구 신사동"
buyer_email: "gildong@gmail.com"
buyer_name: "홍길동"
buyer_postcode: "01181"
buyer_tel: "010-4242-4242"
card_name: "NH채움"
card_number: "485480******5777"
card_quota: 0
currency: "KRW"
custom_data: null
imp_uid: "imp_960467033603"
merchant_uid: "41ds5kmdkwlhtj45slgl5j"
name: "그림한글 수강증(평가판)"
paid_amount: 3000
paid_at: 1666332930
pay_method: "card"
pg_provider: "danal_tpay"
pg_tid: "202210211507470932374400"
pg_type: "payment"
receipt_url: "https://www.danalpay.com/receipt/creditcard/view.aspx?dataType=receipt&cpid=9810030929&data=PNHNG2anHvgIECQKN0SnWzgV%2BXNndCMuYZIQyef72N7R8lanPWQKidCdoZO0eZVz"
status
: 
"paid"
success
: 
true
```
## 1.1. 취소버튼

```
{
  "success":false,
  "imp_uid":"imp_690611681845",
  "merchant_uid":"igkyqgug2sa4wtn3dkufg",
  "pay_method":"card",
  "pg_provider":"danal_tpay",
  "pg_type":"payment",
  "error_msg":"사용자가 결제를 취소하셨습니다"
}
```