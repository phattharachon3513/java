(ตรวจในห้อง 3 คะแนน)

# แบบฝึกหัด Chapter 2: ค่าเริ่มต้น final/var และตัวดำเนินการ (สไลด์ 37–48)

---

## ตอนที่ 1: Primitive vs Reference

**1.1** จัดกลุ่มชนิดข้อมูลต่อไปนี้ว่าเป็น primitive หรือ reference

`int`, `String`, `double`, `int[]`, `char`, `boolean`, `long`, `Scanner`

**คำตอบ:**
- Primitive: `int`, `double`, `char`, `boolean`, `long`
- Reference: `String`, `int[]`, `Scanner`

**1.2** ถูกหรือผิด

- ก) `boolean` มีขนาดตายตัวและเก็บค่าได้แค่ `true` / `false`
- ข) ตัวแปรชนิด `String` เก็บตัวอักษรไว้ในตัวแปรโดยตรง
- ค) `char` เป็นชนิดข้อมูลอ้างอิง

**คำตอบ:** ก) ผิด — เก็บค่าได้เพียง `true` หรือ `false` แต่ Java ไม่ได้กำหนดขนาดการจัดเก็บของ `boolean` ไว้ตายตัว, ข) ผิด, ค) ผิด

---

## ตอนที่ 2: ค่าเริ่มต้น (Default Values) 

**2.1** เติมค่าเริ่มต้นของ field แต่ละตัว

```java
static double price;   // ____
static boolean ok;     // ____
static String name;    // ____
static long big;       // ____
```

**คำตอบ:** `price = 0.0`, `ok = false`, `name = null`, `big = 0L`

**2.2** โปรแกรมนี้แสดงผลอะไร

```java
String[] s = new String[2];
double[] d = new double[3];
boolean[] b = new boolean[2];
System.out.println(s[0]);
System.out.println(d[1]);
System.out.println(b[1]);
```

**คำตอบ:**
```text
null
0.0
false
```

**2.3** โค้ดนี้คอมไพล์ผ่านไหม ถ้าไม่ผ่าน error เพราะอะไร และแก้อย่างไร

```java
public static void main(String[] args) {
    int count;
    count++;
    System.out.println(count);
}
```

**คำตอบ:** ไม่ผ่าน เพราะ local variable `count` ยังไม่ได้กำหนดค่าเริ่มต้นก่อนใช้ใน `count++` แก้โดยเขียน `int count = 0;`

**2.4** ข้อใด **ไม่** ได้ค่าเริ่มต้นอัตโนมัติ

- ก) field ของคลาส
- ข) สมาชิกของ array ที่สร้างด้วย new
- ค) ตัวแปร local ใน main

**คำตอบ:** ค) ตัวแปร local ใน `main`

---

## ตอนที่ 3: final และ var

**3.1** บรรทัดไหน error

```java
final int MAX_SCORE = 100;
final double PI = 3.14159;
System.out.println(MAX_SCORE + 1);   // (1)
MAX_SCORE = 120;                     // (2)
double area = PI * 2 * 2;            // (3)
```

**คำตอบ:** บรรทัด (2) error เพราะไม่สามารถกำหนดค่าใหม่ให้ตัวแปร `final` ได้ ส่วน (1) และ (3) ไม่ error

**3.2** คอมไพเลอร์อนุมานชนิดข้อมูลของตัวแปรเหล่านี้เป็นอะไร

```java
var a = 3.5;
var b = 'A';
var c = 10L;
var d = "Java";
var e = 100;
```

**คำตอบ:** `a` เป็น `double`, `b` เป็น `char`, `c` เป็น `long`, `d` เป็น `String`, `e` เป็น `int`

**3.3** บรรทัดไหน error และเพราะอะไร

```java
var x;              // (1)
var y = 5;          // (2)
y = 10;             // (3)
y = 2.5;            // (4)
```

**คำตอบ:** บรรทัด (1) error เพราะ `var` ต้องประกาศพร้อมค่าเริ่มต้น บรรทัด (4) error เพราะ `y` ถูกอนุมานเป็น `int` จึงรับค่า `double` ไม่ได้ ส่วน (2) และ (3) ไม่ error

**3.4** เขียนประกาศค่าคงที่ อัตราค่าส่ง 50 บาท และจำนวนวันในสัปดาห์ 7 วัน โดยตั้งชื่อตามแบบแผนของค่าคงที่

**คำตอบ:**
```java
final int SHIPPING_RATE = 50;
final int DAYS_PER_WEEK = 7;
```

---

## ตอนที่ 4: ตัวดำเนินการคณิตศาสตร์และ shorthand 

**4.1** หาผลลัพธ์

| ข้อ | นิพจน์ | ผลลัพธ์ |
|---|---|---|
| ก | `17 / 5` | `3` |
| ข | `17 % 5` | `2` |
| ค | `17.0 / 5` | `3.4` |
| ง | `2 + 3 * 4` | `14` |
| จ | `(2 + 3) * 4` | `20` |
| ฉ | `10 / 4 * 4` | `8` |
| ช | `10 % 3 * 2` | `2` |

**4.2** ค่า x สุดท้ายเป็นเท่าไร

```java
int x = 10;
x += 5;
x *= 2;
x -= 6;
x++;
x--;
x--;
System.out.println(x);
```

**คำตอบ:** `x` สุดท้ายเท่ากับ `23`

---

## ตอนที่ 5: ตัวดำเนินการตรรกะ 

**5.1** กำหนดให้

```java
int score = 75;
boolean absent = false;
boolean hw = true;
```

แต่ละนิพจน์ได้ true หรือ false

| ข้อ | นิพจน์ | ผลลัพธ์ |
|---|---|---|
| ก | `score >= 50 && !absent` | `true` |
| ข | `score >= 80 \|\| hw` | `true` |
| ค | `!(score < 60)` | `true` |
| ง | `score > 70 && score < 80` | `true` |
| จ | `!hw \|\| absent` | `false` |

**5.2** เขียนนิพจน์ boolean ว่า "อายุตั้งแต่ 18 ถึง 60 ปี และมีใบขับขี่ (`hasLicense`)"

**คำตอบ:**
```java
age >= 18 && age <= 60 && hasLicense
```

---

