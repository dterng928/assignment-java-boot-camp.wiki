## Flow Story

flow นี้เป็น flow ของระบบ [E-commerce system](https://github.com/up1/course_microservices-3-days/blob/master/slide/01-DESIGN-MICROSERVICE-WORKSHOP.pdf) **โดยที่ user หรือบุคคลที่ใช้งานได้ทำการlogin หรือเป็นสมาชิกของระบบอยู่แล้ว**

### 1. ค้นหา product ด้วยชื่อ "Flowflex" ผลลัพธ์ที่ได้คือ
```
{
    products:[
        {
            "id" : "1",
            "name": "Flowflex",
            "price": "95"
        },
        {
            "id" : "2",
            "name": "Set 10 Flowflex",
            "price": "1350"
        },
        {
            "id" : "3",
            "name": "Set 10 Flowflex",
            "price": "650"
        }
    ]
}
```

### 2. user ทำการเลือก product "Flowflex 2:1" website แสดงข้อมูลสินค้าดังนี้
```
product:{
    "id" : "1",
    "sku": "3438825297_TH-11111021111",
    "name": "Flowflex 2:1",
    "brand": "flowflex",
    "price": "95"
}
```

### 3. user กดใส่สินค้าลงตะกร้า website เปลี่ยนมาที่หน้าแสดงข้อมูลสินค้าภายในตะกร้า

### 4. user กดชำระสินค้า website แสดงข้อมูลที่อยู่จัดส่งของ user

### 5. user กดดำเนินการต่อ website จะแสดงตัวเลือกการชำระเงิน บัคร credit, เก็บเงินปลายทาง

### 6. user กดสั่งซื้อสินค้า website โหลดข้อมูล Summary สำหรับการสั่งซื้อในครั้งนี้

