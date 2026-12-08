# 📘 คู่มือสอบภาคปฏิบัติ REST API ฉบับสมบูรณ์แบบ (Express + Prisma 7 + Zod)

---

## 📑 สารบัญ
1. [สถาปัตยกรรมและโครงสร้างไฟล์ในโปรเจกต์](#1-สถาปัตยกรรมและโครงสร้างไฟล์ในโปรเจกต์)
2. [แผนผังการไหลของข้อมูล (Request Lifecycle)](#2-แผนผังการไหลของข้อมูล-request-lifecycle)
3. [ขั้นตอนการลงมือทำในห้องสอบ (Step-by-Step)](#3-ขั้นตอนการลงมือทำในห้องสอบ-step-by-step)
4. [โค้ดแม่แบบฉบับเต็มพร้อมจุดแก้ `[TODO]` ทั้ง 4 ไฟล์](#4-โค้ดแม่แบบฉบับเต็มพร้อมจุดแก้-todo-ทั้ง-4-ไฟล์)
5. [คู่มือเลือกใช้เครื่องมือใน `common-schema.js`](#5-คู่มือเลือกใช้เครื่องมือใน-common-schemajs)
6. [คำสั่ง Prisma 7 CLI ที่ต้องใช้ในห้องสอบ](#6-คำสั่ง-prisma-7-cli-ที่ต้องใช้ในห้องสอบ)
7. [การ Join ตารางใน Prisma (Relation Filter, Nested Include & Raw SQL)](#7-การ-join-ตารางใน-prisma-relation-filter-nested-include--raw-sql)
8. [สูตรสำเร็จรับมือโจทย์ขั้นสูง (Nested Write, Transaction & Business Logic)](#8-สูตรสำเร็จรับมือโจทย์ขั้นสูง-nested-write-transaction--business-logic)
9. [ตารางแก้ปัญหาเฉพาะหน้า (Troubleshooting Guide)](#9-ตารางแก้ปัญหาเฉพาะหน้า-troubleshooting-guide)
10. [เช็กลิสต์ก่อนส่งข้อสอบ (Pre-Submission Checklist)](#10-เช็กลิสต์ก่อนส่งข้อสอบ-pre-submission-checklist)

---

## 1. สถาปัตยกรรมและโครงสร้างไฟล์ในโปรเจกต์

อ้างอิงจากโครงสร้างโฟลเดอร์ตั้งต้นของข้อสอบ (`final-exam-for-6812346789`):

```text
final-exam-for-6812346789/
├── prisma/
│   └── schema.prisma               # [อ่าน/แก้ตามโจทย์] โครงสร้างตารางฐานข้อมูลและ Relations
├── prisma7.config.ts               # [สำคัญมาก!] ไฟล์ Config ของ Prisma 7 (ต้องส่ง --config prisma7.config.ts ตอนรัน CLI)
├── src/
│   ├── configs/
│   │   └── prisma-client.js        # [ห้ามแก้] ตัวเชื่อมต่อฐานข้อมูล Prisma
│   ├── middlewares/
│   │   ├── error-handler.js        # [เปิดอ่าน] ตัวจัดการ Error กลางของระบบ (400, 404, 409, 500)
│   │   └── validate.js             # [ห้ามแก้] Middleware ตรวจ Zod (validate) และ JSON (requireJson)
│   ├── routes/
│   │   ├── api-response.js         # [เปิดอ่าน] ฟังก์ชันจัดรูปแบบ JSON Response ขาออก
│   │   └── sample-route.js         # [ต้องเขียน] กำหนดเส้นทาง API (GET, POST, PUT/PATCH, DELETE)
│   ├── schemas/
│   │   ├── common-schema.js        # [ห้ามแก้] คลังกฎ Zod สำเร็จรูป (idSchema, text, priceSchema ฯลฯ)
│   │   └── sample-zod-schema.js    # [ต้องเขียน] สร้างกฎตรวจสอบข้อมูลเฉพาะของตารางที่สอบ
│   ├── services/
│   │   └── example-service.js      # [ต้องเขียน] เขียนคำสั่ง Prisma จัดการฐานข้อมูล (CRUD + Join + Pagination)
│   └── app-for-6812346789.js       # [ต้องแก้] ไฟล์หลักสำหรับเปิด Server และเชื่อมต่อ Route
├── .env                            # ไฟล์ตั้งค่า Database URL และ Port
└── package.json                    # ตรวจสอบชื่อไฟล์เริ่มต้นใน "scripts"
```

---

## 2. แผนผังการไหลของข้อมูล (Request Lifecycle)

ทำความเข้าใจเส้นทางวิ่งของข้อมูล เพื่อไม่ให้ดึงตัวแปรผิดที่:

```text
Client (Postman / Thunder Client)
   │
   ▼  ส่ง HTTP Request (เช่น POST /api/products พร้อม JSON Body)
[1. src/app-for-6812346789.js]
   │  • express.json() แปลง JSON String เป็น Object เก็บใน req.body
   │  • จับคู่ URL Path ส่งต่อไปยัง Router ที่กำหนด
   ▼
[2. src/routes/sample-route.js]
   │  • ด่านที่ 1: requireJson -> เช็ก Header "Content-Type: application/json" (ถ้าไม่ใช่ -> ดีดกลับ 415)
   │  • ด่านที่ 2: validate(...) -> ตรวจโครงสร้างและแปลงชนิดข้อมูลด้วย Zod (ถ้าผิด -> ดีดกลับ 400)
   │  • สำคัญ: ข้อมูลที่ผ่านการแปลงชนิดแล้ว (เช่น BigInt, Number, Date) จะถูกเก็บไว้ใน res.locals.input
   ▼
[3. src/services/example-service.js]
   │  • รับค่าที่ปลอดภัยจาก res.locals.input มาสั่งงาน Prisma (findMany, findUnique, create, update, delete)
   │  • คืนค่าผลลัพธ์จากฐานข้อมูลกลับไปให้ Router
   ▼
[4. src/routes/api-response.js]
   │  • ห่อข้อมูลด้วยฟังก์ชัน apiResponse(res, data, paginated, statusCode)
   │  • แปลง BigInt เป็น String อัตโนมัติ (ผ่าน json replacer ในไฟล์หลัก) และส่งกลับ Client
```

---

## 3. ขั้นตอนการลงมือทำในห้องสอบ (Step-by-Step)

### ⏱️ ขั้นที่ 1: ตั้งค่าเริ่มต้นและสำรวจไฟล์ (5 นาทีแรก)
1. **แก้รหัสนักศึกษา:**
   - เปิด `src/app-for-6812346789.js` เปลี่ยน `const STUDENT_ID = 6812346789` เป็นรหัสของคุณ
   - *เช็กโจทย์:* หากโจทย์สั่งให้เปลี่ยนชื่อไฟล์ `app-for-6812346789.js` เป็นรหัสของคุณ ให้ Rename ไฟล์ แล้วเข้าไปแก้ชื่อไฟล์ใน `package.json` ตรง `"scripts": { "start": "node src/app-for-..." }` ให้ตรงกันด้วย
2. **เปิดอ่าน 3 ไฟล์สำคัญ:**
   - `prisma/schema.prisma`: จดชื่อ Model (เวลาเรียกใช้ใน Prisma ต้องขึ้นต้นด้วย **ตัวพิมพ์เล็ก** เช่น `model OrderItem` -> `prisma.orderItem`) และดูชนิดข้อมูลแต่ละคอลัมน์
   - `src/middlewares/error-handler.js`: ดูว่าอาจารย์เขียนดัก Error อะไรไว้บ้าง (เช่น ดัก Prisma Error `P2025` แปลว่าหา Record ไม่เจอ -> ส่ง 404 หรือดัก `P2002` แปลว่าข้อมูลซ้ำ -> ส่ง 409 หรือไม่)
   - `src/routes/api-response.js`: ดูลำดับพารามิเตอร์ของฟังก์ชัน `apiResponse`

### ⏱️ ขั้นที่ 2: เขียนไฟล์ Schema (`src/schemas/sample-zod-schema.js`)
- สร้างกฎสำหรับ `body` (สร้าง/แก้ไข), `params` (`:id`), และ `query` (ค้นหา/แบ่งหน้า) โดยดึงตัวช่วยจาก `common-schema.js` มาใช้ให้ตรงกับชนิดข้อมูลใน `schema.prisma`

### ⏱️ ขั้นที่ 3: เขียนไฟล์ Service (`src/services/example-service.js`)
- เขียนฟังก์ชันจัดการฐานข้อมูลทั้ง 5 ตัว (`getAllObjects`, `getObject`, `createObject`, `updateObject`, `removeObject`) และใส่เงื่อนไขพิเศษตามโจทย์ (เช่น `include`, `where`, `transaction`)

### ⏱️ ขั้นที่ 4: เขียนไฟล์ Router และเชื่อมต่อในไฟล์หลัก
- เติมโค้ดใน `src/routes/sample-route.js` โดยดึงข้อมูลจาก `res.locals.input` เท่านั้น
- เปิดคอมเมนต์เชื่อมต่อ Route ใน `src/app-for-6812346789.js` (แก้ `appForId` เป็น `app`) และต่อ `errorHandler` ไว้ล่างสุด

---

## 4. โค้ดแม่แบบฉบับเต็มพร้อมจุดแก้ `[TODO]` ทั้ง 4 ไฟล์

### 📄 ไฟล์ที่ 1: `src/schemas/sample-zod-schema.js`

```javascript
import { z } from 'zod';
import { 
    idSchema, 
    idParamsSchema, 
    text, 
    capitalText, 
    priceSchema, 
    dateSchema, 
    paginationFields, 
    booleanQuery, 
    nonEmptyPatch 
} from './common-schema.js';

// 1. กฎสำหรับ Body ตอนสร้างข้อมูลใหม่ (POST) และแก้ไขทั้งก้อน (PUT)
export const bodySchema = z.strictObject({
    // [TODO: แก้ตรงนี้] ปรับฟิลด์ให้ตรงกับตารางใน prisma/schema.prisma
    // หมายเหตุ: หากฟิลด์ไหนใน schema.prisma มีเครื่องหมาย ? (เช่น description String?) ให้ต่อท้ายด้วย .optional() หรือ .nullable()
    name: text(100),                          // ข้อความ 1-100 ตัวอักษร (ตัดช่องว่างให้)
    code: capitalText,                        // ตัวพิมพ์ใหญ่ 3 ตัว เช่น "THB", "USD"
    price: priceSchema,                       // รับ string "199.50" -> แปลงเป็น Number
    releaseDate: dateSchema.optional(),       // รับ "YYYY-MM-DD" -> แปลงเป็น Date UTC
    isActive: z.boolean().default(true),      // รับ boolean
    status: z.enum(['PENDING', 'ACTIVE']),    // รับค่าเฉพาะในรายการที่กำหนด
    // categoryId: idSchema,                  // เปิดใช้ถ้ามี Foreign Key เชื่อมตารางอื่น (แปลงเป็น BigInt)
});

// 2. กฎสำหรับ Body ตอนแก้ไขบางส่วน (PATCH) - ครอบด้วย nonEmptyPatch บังคับส่งอย่างน้อย 1 ฟิลด์
export const patchBodySchema = nonEmptyPatch(bodySchema);

// 3. กฎสำหรับ Query String ตอนดึงข้อมูลทั้งหมด (GET /)
export const querySchema = z.strictObject({
    ...paginationFields, // มี page (default 1) และ limit (default 10) ให้อัตโนมัติ
    
    // [TODO: แก้ตรงนี้] เพิ่มตัวแปรสำหรับค้นหา/กรองข้อมูลตามที่โจทย์สั่ง (ต้องมี .optional() เสมอ)
    search: text(50).optional(),
    isActive: booleanQuery.optional(),
    status: z.enum(['PENDING', 'ACTIVE']).optional(),
});

// 4. กฎสำหรับ URL Parameter ตอนดึง/แก้/ลบ รายตัว (/:id)
export const paramsSchema = idParamsSchema;
```

---

### 📄 ไฟล์ที่ 2: `src/services/example-service.js`

```javascript
import { prisma } from '../configs/prisma-client.js';

// [TODO: แก้ตรงนี้] เปลี่ยนคำว่า item เป็นชื่อ Model ใน schema.prisma (ตัวแรกพิมพ์เล็กเสมอ!)
const MODEL = prisma.item; 

// 1. ดึงข้อมูล 1 รายการตาม ID (id ถูกแปลงเป็น BigInt แล้วจาก Zod)
export async function getObject(id) {
    return await MODEL.findUnique({
        where: { id },
        // [TODO: แก้ตรงนี้] หากโจทย์สั่งให้แสดงข้อมูลตารางที่เชื่อมกันด้วย ให้เปิดคอมเมนต์และใส่ชื่อ Relation
        // include: { category: true },
    });
}

// 2. ดึงข้อมูลทั้งหมด + แบ่งหน้า (Pagination) + ค้นหา/กรอง (Filter)
export async function getAllObjects(query) {
    // [TODO: แก้ตรงนี้] ดึงตัวแปรค้นหาให้ตรงกับที่ประกาศไว้ใน querySchema
    const { page, limit, search, isActive, status } = query; 
    const skip = (page - 1) * limit;

    // [TODO: แก้ตรงนี้] สร้างเงื่อนไขการค้นหา (ถ้าตัวแปรเป็น undefined ตัว Prisma จะข้ามเงื่อนไขนั้นให้เอง)
    const where = {
        isActive,
        status,
        name: search ? { contains: search } : undefined,
    };

    // รันคำสั่งดึงข้อมูลและนับจำนวนทั้งหมดพร้อมกัน
    const [objects, totalItems] = await Promise.all([
        MODEL.findMany({
            where,
            skip,
            take: limit,
            // [TODO: แก้ตรงนี้] ปรับการเรียงลำดับตามโจทย์ ('asc' = น้อยไปมาก, 'desc' = มากไปน้อย)
            orderBy: { id: 'desc' },
            // include: { category: true }, // เปิดใช้ถ้าต้องดึงข้อมูลตารางที่เชื่อมกัน
        }),
        MODEL.count({ where }),
    ]);

    const totalPages = Math.ceil(totalItems / limit);

    return {
        objects,
        paginated: { page, limit, totalItems, totalPages },
    };
}

// 3. สร้างข้อมูลใหม่
export async function createObject(data) {
    // [TODO: แก้ตรงนี้] หากโจทย์มีเงื่อนไขพิเศษก่อนสร้าง (เช่น ห้าม code ซ้ำ) ให้เขียนเช็กตรงนี้
    return await MODEL.create({
        data,
    });
}

// 4. แก้ไขข้อมูลตาม ID
export async function updateObject(id, data) {
    return await MODEL.update({
        where: { id },
        data,
    });
}

// 5. ลบข้อมูลตาม ID
export async function removeObject(id) {
    // [TODO: แก้ตรงนี้] หากโจทย์สั่งให้ทำ Soft Delete (ไม่ได้ลบจริง แค่เปลี่ยนสถานะ)
    // ให้เปลี่ยนบรรทัดล่างเป็น: return await MODEL.update({ where: { id }, data: { isActive: false } });
    return await MODEL.delete({
        where: { id },
    });
}
```

---

### 📄 ไฟล์ที่ 3: `src/routes/sample-route.js`

```javascript
import express from 'express';
import { validate, requireJson } from '../middlewares/validate.js';
import { apiResponse } from './api-response.js';
import { 
    bodySchema, 
    patchBodySchema, 
    querySchema, 
    paramsSchema 
} from '../schemas/sample-zod-schema.js';
import { 
    getAllObjects, 
    getObject, 
    createObject, 
    updateObject, 
    removeObject 
} from '../services/example-service.js';

const router = express.Router();

// 1. GET / -> ดึงข้อมูลทั้งหมด + แบ่งหน้า (ห้ามใส่ requireJson!)
router.get('/', validate({ query: querySchema }), async (req, res, next) => {
    try {
        const { query } = res.locals.input;
        const { objects, paginated } = await getAllObjects(query);
        return apiResponse(res, objects, paginated, 200);
    } catch (err) {
        next(err);
    }
});

// 2. GET /:id -> ดึงข้อมูลรายตัวตาม ID (ห้ามใส่ requireJson!)
router.get('/:id', validate({ params: paramsSchema }), async (req, res, next) => {
    try {
        const { id } = res.locals.input.params;
        const item = await getObject(id);
        
        if (!item) {
            return res.status(404).json({ 
                status: 'error', 
                message: `Resource with ID ${id} not found` 
            });
        }
        return apiResponse(res, item, null, 200);
    } catch (err) {
        next(err);
    }
});

// 3. POST / -> สร้างข้อมูลใหม่ (ต้องใส่ requireJson)
router.post('/', requireJson, validate({ body: bodySchema }), async (req, res, next) => {
    try {
        const { body } = res.locals.input;
        const created = await createObject(body);
        return apiResponse(res, created, null, 201);
    } catch (err) {
        next(err);
    }
});

// 4. PUT /:id -> แก้ไขข้อมูลทั้งก้อน (ต้องใส่ requireJson)
router.put('/:id', requireJson, validate({ params: paramsSchema, body: bodySchema }), async (req, res, next) => {
    try {
        const { params, body } = res.locals.input;
        const updated = await updateObject(params.id, body);
        return apiResponse(res, updated, null, 200);
    } catch (err) {
        next(err);
    }
});

// 5. PATCH /:id -> แก้ไขข้อมูลบางส่วน (ต้องใส่ requireJson)
router.patch('/:id', requireJson, validate({ params: paramsSchema, body: patchBodySchema }), async (req, res, next) => {
    try {
        const { params, body } = res.locals.input;
        const updated = await updateObject(params.id, body);
        return apiResponse(res, updated, null, 200);
    } catch (err) {
        next(err);
    }
});

// 6. DELETE /:id -> ลบข้อมูลตาม ID (ห้ามใส่ requireJson!)
router.delete('/:id', validate({ params: paramsSchema }), async (req, res, next) => {
    try {
        const { id } = res.locals.input.params;
        const deleted = await removeObject(id);
        // [TODO: เช็กโจทย์] หากโจทย์สั่งส่ง 204 ให้ใช้ res.status(204).send() หากส่งข้อมูลที่ลบกลับให้ใช้ 200
        return apiResponse(res, deleted, null, 200);
    } catch (err) {
        next(err);
    }
});

export default router;
```

---

### 📄 ไฟล์ที่ 4: `src/app-for-6812346789.js`

```javascript
import express from 'express';
import { errorHandler } from './middlewares/error-handler.js';
// [TODO: แก้ตรงนี้] Import Router ที่คุณเขียนเสร็จแล้ว
import sampleRouter from './routes/sample-route.js';

const app = express();
// [TODO: แก้ตรงนี้] เปลี่ยนรหัสนักศึกษาให้ตรงกับตัวเอง
const STUDENT_ID = 6812346789;
const PORT = process.env.PORT || 3000;

// ตั้งค่าให้ JSON.stringify แปลง BigInt เป็น String อัตโนมัติ (ห้ามลบเด็ดขาด!)
app.set('json replacer', (key, value) => 
    typeof value === 'bigint' ? value.toString() : value
);

// Middleware พื้นฐานสำหรับอ่าน JSON Body
app.use(express.json());

// Endpoint ตรวจสอบสถานะ Server
app.get('/', (req, res) => {
    res.json({ message: `REST API Exam Server for Student ID: ${STUDENT_ID}` });
});

// [TODO: แก้ตรงนี้] เปิดใช้งาน Route และตั้ง Path ให้ตรงกับโจทย์ (ระวังเอกพจน์/พหูพจน์)
app.use('/api/items', sampleRouter);

// ตัวจัดการ Error กลางของระบบ (ต้องอยู่ล่างสุดเสมอหลัง Route ทั้งหมด!)
app.use(errorHandler);

app.listen(PORT, () => {
    console.log(`Server is running on http://localhost:${PORT}`);
});
```

---

## 5. คู่มือเลือกใช้เครื่องมือใน `common-schema.js`

เปิดดูไฟล์ `src/schemas/common-schema.js` ก่อนเริ่มเขียน เพื่อให้เรียกชื่อฟังก์ชันและเข้าใจพฤติกรรมการแปลงข้อมูลได้เป๊ะที่สุด:

| ตัวช่วยใน `common-schema.js` | รับค่า Input แบบไหน | แปลงค่าเป็นชนิดอะไร (Output) | เหมาะกับคอลัมน์ใน `schema.prisma` |
| :--- | :--- | :--- | :--- |
| **`idSchema`** | ตัวเลขจำนวนเต็มบวก เช่น `"12"` หรือ `12` | `BigInt` (`12n`) | `BigInt` (เช่น Foreign Key `categoryId`) |
| **`idParamsSchema`** | Object `{ id: "12" }` จาก URL Parameter | `{ id: 12n }` (`BigInt`) | ใช้ครอบ `params` ใน Route `/:id` |
| **`text(maxLen)`** | String (ตัดช่องว่างหน้า-หลังให้ด้วย `.trim()`) | `String` | `String` / `VarChar` (เช่น `name`, `title`) |
| **`capitalText`** | String ตัวพิมพ์ใหญ่ล้วน (เช่น `"THB"`, `"USA"`) | `String` | `Char(3)` / รหัสย่อ |
| **`priceSchema`** | String ตัวเลขทศนิยม เช่น `"199.50"` | `Number` (`199.5`) | `Decimal` / `Float` |
| **`dateSchema`** | String วันที่รูปแบบ `"YYYY-MM-DD"` | `Date` (UTC Date Object) | `DateTime` / `Date` |
| **`paginationFields`** | Query `?page=1&limit=10` (ถ้าไม่ส่งใช้ค่า Default) | `{ page: Number, limit: Number }` | ใช้ spread `...paginationFields` ใน `querySchema` |
| **`booleanQuery`** | Query String `"true"` หรือ `"false"` | `Boolean` (`true` / `false`) | ใช้กรองคอลัมน์ `Boolean` ใน `querySchema` |
| **`nonEmptyPatch(schema)`** | Object ที่มีอย่างน้อย 1 ฟิลด์จาก `schema` | Object ของฟิลด์ที่ส่งมา | ใช้ครอบ `bodySchema` สำหรับ `PATCH /:id` |

---

## 6. คำสั่ง Prisma 7 CLI ที่ต้องใช้ในห้องสอบ

**🚨 ข้อควรระวังสูงสุด:** โปรเจกต์นี้ใช้ **Prisma 7** ซึ่งมีไฟล์ตั้งค่าชื่อ `prisma7.config.ts` อยู่ที่ Root โปรเจกต์ เวลาสั่งรันคำสั่ง `npx prisma ...` **ต้องแนบ `--config prisma7.config.ts` เสมอ** (หรือเช็ก script ใน `package.json` ว่าอาจารย์ผูกคำสั่งย่อไว้ให้แล้วหรือยัง)

```bash
# 1. ดึงโครงสร้างตารางจากฐานข้อมูลจริงมาสร้างเป็น schema.prisma (กรณีฐานข้อมูลมีตารางอยู่แล้ว)
npx prisma db pull --config prisma7.config.ts

# 2. สร้าง/อัปเดต Prisma Client ให้รู้จัก Model และคอลัมน์ล่าสุด (รันทุกครั้งหลังแก้ schema.prisma!)
npx prisma generate --config prisma7.config.ts

# 3. ดันโครงสร้างจาก schema.prisma ไปสร้างตารางในฐานข้อมูล (กรณีโจทย์ให้แก้/เพิ่มตารางเอง)
npx prisma db push --config prisma7.config.ts

# 4. เปิดหน้าเว็บ GUI ดูข้อมูลในฐานข้อมูลแบบสดๆ (สะดวกมากเวลาเช็กข้อมูลหลังยิง POST/PUT/DELETE)
npx prisma studio --config prisma7.config.ts
```

---

## 7. การ Join ตารางใน Prisma (Relation Filter, Nested Include & Raw SQL)

### 7.1 Join แบบดึงข้อมูลตารางที่เชื่อมกัน (`include` และ `select`)
ใช้แทน `LEFT JOIN` เพื่อดึงข้อมูลตารางแม่หรือตารางลูกมาแสดงพร้อมกัน:

```javascript
// 1. ดึงข้อมูลสินค้า พร้อมข้อมูลหมวดหมู่ทั้งหมด (เหมือน SELECT * FROM Product LEFT JOIN Category)
const product = await prisma.product.findUnique({
    where: { id },
    include: {
        category: true, // ดึงทุกคอลัมน์ของตาราง Category มาด้วย
    },
});

// 2. เลือกดึงเฉพาะบางคอลัมน์ (ประหยัด Bandwidth และซ่อนข้อมูลที่ไม่จำเป็น)
const productSelected = await prisma.product.findUnique({
    where: { id },
    select: {
        id: true,
        name: true,
        price: true,
        category: {
            select: {
                id: true,
                name: true, // ดึงแค่ชื่อหมวดหมู่
            },
        },
    },
});

// 3. Join ซ้อนหลายชั้น (Nested Join เช่น Order -> OrderItem -> Product)
const order = await prisma.order.findUnique({
    where: { id },
    include: {
        items: {                // ชั้นที่ 1: ดึงรายการสินค้าในออเดอร์
            include: {
                product: true,  // ชั้นที่ 2: ดึงรายละเอียดสินค้าของแต่ละรายการ
            },
        },
    },
});
```

### 7.2 Join เพื่อกรองข้อมูลข้ามตาราง (`Relational Filter` ใน `where`)
ใช้เมื่อโจทย์สั่งให้ **"ค้นหาข้อมูลในตาราง A โดยอ้างอิงเงื่อนไขจากตาราง B"**:

```javascript
// 1. ค้นหาสินค้า (Product) ที่อยู่ในหมวดหมู่ชื่อ "Electronics" (ตารางแม่ -> Many-to-1)
const products = await prisma.product.findMany({
    where: {
        category: {
            name: { contains: 'Electronics' }, // กรองข้ามไปที่ฟิลด์ name ของตาราง Category
            isActive: true,
        },
    },
    include: { category: true },
});

// 2. ค้นหาหมวดหมู่ (Category) ที่มีสินค้าอย่างน้อย 1 ชิ้นที่ราคาเกิน 1,000 บาท (ตารางลูก -> 1-to-Many ใช้คำว่า some)
const categories = await prisma.category.findMany({
    where: {
        products: {
            some: {                         // some = มีอย่างน้อย 1 รายการที่ตรงเงื่อนไข
                price: { gt: 1000 },
            },
        },
    },
    include: { products: true },
});
```

### 7.3 เขียน SQL Join โดยตรง (`$queryRaw` - ท่าไม้ตายเมื่อโจทย์ซับซ้อน)
ใช้เมื่อโจทย์สั่งคำนวณขั้นสูง เช่น `GROUP BY`, `SUM()`, `AVG()`, `HAVING` หรือ Join หลายตารางที่ซับซ้อน:

> **⚠️ ข้อควรระวังสำหรับ `$queryRaw`:**
> * ใช้ Backtick `` ` `` ครอบคำสั่ง SQL และใส่ตัวแปรแบบ `${variable}` ได้เลย (Prisma ป้องกัน SQL Injection ให้อัตโนมัติ)
> * ผลลัพธ์ของ `COUNT()` หรือ `SUM()` มักคืนค่าเป็น `BigInt` หรือ `Decimal`

```javascript
export async function getCategorySummary(minPrice) {
    const result = await prisma.$queryRaw`
        SELECT 
            c.id AS categoryId,
            c.name AS categoryName,
            COUNT(p.id) AS totalProducts,
            SUM(p.price) AS totalValue
        FROM Category c
        INNER JOIN Product p ON c.id = p.categoryId
        WHERE p.price >= ${minPrice}
        GROUP BY c.id, c.name
        ORDER BY totalValue DESC
    `;

    return result;
}
```

#### ตารางเปรียบเทียบ SQL Join กับ Prisma

| คำสั่ง SQL | วิธีเขียนใน Prisma |
| :--- | :--- |
| `LEFT JOIN` (ดึงตารางหลักทั้งหมด แม้ตารางรองจะเป็น NULL) | `include: { relationName: true }` |
| `INNER JOIN` (ดึงเฉพาะแถวที่มีคู่ในตารางรองเท่านั้น) | `where: { relationName: { isNot: null } }, include: { relationName: true }` |
| `JOIN ... WHERE tableB.col = 'val'` | `where: { relationName: { col: 'val' } }` |
| `SELECT a.col1, b.col2 FROM a JOIN b` | `select: { col1: true, relationName: { select: { col2: true } } }` |

---

## 8. สูตรสำเร็จรับมือโจทย์ขั้นสูง (Nested Write, Transaction & Business Logic)

### กรณีที่ 1: สร้างข้อมูลพร้อมกัน 2 ตาราง (Nested Create)
เช่น สร้าง `Order` พร้อมรายการ `OrderItem` หลายรายการใน Request เดียว:
```javascript
export async function createOrderWithItems(orderData) {
    return await prisma.order.create({
        data: {
            customerName: orderData.customerName,
            items: {
                create: orderData.items, // Array ของ { productId, quantity, price }
            },
        },
        include: {
            items: true,
        },
    });
}
```

### กรณีที่ 2: การทำงานแบบ Transaction (ต้องสำเร็จทั้งหมด ไม่งั้นยกเลิกทั้งหมด)
เช่น สร้างรายการสั่งซื้อ **และ** ตัดสต็อกสินค้าพร้อมกัน (ถ้าตัดสต็อกพลาด ให้ยกเลิกการสร้างออเดอร์):
```javascript
export async function processOrder(productId, quantity) {
    return await prisma.$transaction(async (tx) => {
        // 1. ตัดสต็อกสินค้า
        const updatedProduct = await tx.product.update({
            where: { id: productId },
            data: { stock: { decrement: quantity } },
        });

        if (updatedProduct.stock < 0) {
            throw new Error('สินค้าในสต็อกไม่เพียงพอ'); // สั่ง Rollback อัตโนมัติ
        }

        // 2. สร้างประวัติการสั่งซื้อ
        const order = await tx.order.create({
            data: { productId, quantity },
        });

        return order;
    });
}
```

### กรณีที่ 3: ค้นหาแบบช่วงตัวเลข/วันที่ (Range Filter) และค้นหาหลายฟิลด์ (OR Search)
```javascript
const where = {
    // ช่วงราคา (?minPrice=100&maxPrice=500)
    price: (minPrice !== undefined || maxPrice !== undefined) ? {
        gte: minPrice, // >=
        lte: maxPrice, // <=
    } : undefined,

    // ค้นหาคำจากหลายคอลัมน์พร้อมกัน (?search=abc)
    OR: search ? [
        { name: { contains: search } },
        { code: { contains: search } },
    ] : undefined,
};
```

---

## 9. ตารางแก้ปัญหาเฉพาะหน้า (Troubleshooting Guide)

| อาการ / Error Code ที่เจอ | สาเหตุที่แท้จริง | วิธีแก้ไขทันที |
| :--- | :--- | :--- |
| **`415 UNSUPPORTED_MEDIA_TYPE`** ตอนยิง `GET` หรือ `DELETE` | เผลอใส่ `requireJson` ใน Route `GET` หรือ `DELETE` | ลบ `requireJson` ออกจาก Route `GET` และ `DELETE` (ใช้เฉพาะ `POST`, `PUT`, `PATCH`) |
| **`415 UNSUPPORTED_MEDIA_TYPE`** ตอนยิง `POST` / `PUT` | ใน Postman ลืมตั้งค่า Body เป็น `raw` -> `JSON` | เปลี่ยน Body ใน Postman เป็น `JSON` (หรือเช็ก Header `Content-Type: application/json`) |
| **`400 VALIDATION_FAILED`** ตรงฟิลด์ราคา | ส่งราคาเป็นตัวเลข (`"price": 100`) | เปลี่ยนใน JSON ตอนทดสอบให้ส่งเป็น String (`"price": "100"` หรือ `"100.00"`) |
| **`400 VALIDATION_FAILED`** โดยไม่ทราบสาเหตุ | ส่งฟิลด์เกินกว่าที่กำหนดใน `z.strictObject` | เช็ก Key ใน JSON ที่ส่งไปว่าสะกดตรงกับ Schema ทุกตัวอักษร และไม่มีฟิลด์เกิน |
| **`PrismaClientValidationError: Expected BigInt, provided String`** | ใน Route เผลอใช้ `req.params.id` แทน `res.locals.input.params.id` | เปลี่ยนไปดึงค่าจาก `res.locals.input.params.id` เสมอ |
| **`TypeError: Do not know how to serialize a BigInt`** | ลบบรรทัด `app.set("json replacer", ...)` ในไฟล์หลักออก | คืนค่า `app.set("json replacer", ...)` ไว้ในไฟล์หลักก่อนประกาศ Route |
| **`ReferenceError: appForId is not defined`** | เปิดคอมเมนต์บรรทัด Route ในไฟล์หลักแล้วลืมแก้ชื่อตัวแปร | แก้จาก `appForId.use(...)` เป็น `app.use(...)` |
| **Server แครชเมื่อแก้/ลบ ID ที่ไม่มีอยู่จริง (`P2025`)** | ไม่ได้ต่อ `errorHandler` หรือไม่ได้เช็กว่ามีข้อมูลก่อนแก้/ลบ | ใส่ `app.use(errorHandler)` ไว้ล่างสุดในไฟล์หลัก หรือเช็ก `const item = await getObject(id)` ก่อนสั่งแก้/ลบ |
| **ยิง Request แล้วหมุนค้างตลอดกาล (Timeout)** | ลืมใส่ `return` หน้า `apiResponse(...)` ใน Route | เติม `return` หน้า `apiResponse(...)` ทุกจุด |

---

## 10. เช็กลิสต์ก่อนส่งข้อสอบ (Pre-Submission Checklist)

- [ ] **รหัสนักศึกษา:** แก้เลข `STUDENT_ID` ในไฟล์หลัก (และชื่อไฟล์ / `package.json` หากโจทย์สั่ง) เป็นรหัสของตัวเองแล้ว
- [ ] **Endpoint Path:** ชื่อ Path ใน `app.use("/api/...", ...)` ตรงกับที่โจทย์กำหนดทุกตัวอักษร (ระวังเอกพจน์/พหูพจน์ เช่น `/api/product` vs `/api/products`)
- [ ] **HTTP Methods & Status Codes:**
  - `GET` สำเร็จ -> ส่ง `200 OK` (พร้อม `paginated` สำหรับ Get All)
  - `POST` สร้างสำเร็จ -> ส่ง `201 Created`
  - `PUT` / `PATCH` แก้ไขสำเร็จ -> ส่ง `200 OK`
  - `DELETE` ลบสำเร็จ -> ส่ง `200 OK` หรือ `204 No Content` (เช็กตามโจทย์)
  - หาข้อมูลไม่เจอ (`:id` ไม่มีในระบบ) -> ส่ง `404 Not Found`
- [ ] **ทดสอบรันจริง:** ลองปิด Server แล้วรัน `npm start` ใหม่ตั้งแต่ต้น ทดสอบยิง API ครบทุกเส้นทางแล้วไม่มี Error ค้างใน Terminal