# คู่มือขั้นตอนการทำข้อสอบจาก Template (INT-161)

เอกสารสรุปขั้นตอนการพัฒนา REST API จากโปรเจกต์ Template (`Express 5 + Prisma 7 + MariaDB/MySQL Adapter + Zod 4`) ตั้งแต่เริ่มต้นจนทดสอบเสร็จสมบูรณ์ พร้อมสรุปการใช้งาน Zod, `validate.js` และจุดกับดักที่ต้องระวัง

---

## 1. ภาพรวมโครงสร้างโปรเจกต์ Template

```text
final-exam-for-6812346789/
├── .env                          ← [ต้องแก้] ยังว่างอยู่ ต้องใส่ค่าเชื่อมต่อ DB ทั้ง 2 ชุด
├── package.json                  ← [ต้องแก้] เปลี่ยนชื่อโปรเจกต์ / เพิ่ม script รัน
├── prisma7.config.ts             ← [พร้อมใช้] Prisma CLI โหลดไฟล์นี้ให้อัตโนมัติ
├── prisma/
│   └── schema.prisma             ← [ต้องทำ] ยังไม่มี model (ต้อง db pull / เขียน model)
└── src/
    ├── app-for-6812346789.js     ← [ต้องแก้] เปลี่ยนรหัส นศ., ผูก route, ผูก errorHandler
    ├── configs/
    │   └── prisma-client.js      ← [ต้องตรวจ] ตั้งค่า PrismaMariaDb adapter
    ├── middlewares/
    │   ├── validate.js           ← [พร้อมใช้] Middleware ตรวจ Zod (body/params/query) + requireJson
    │   └── error-handler.js      ← [พร้อมใช้] AppError + แปลง Prisma error (P2002/P2003/P2025)
    ├── routes/
    │   ├── api-response.js       ← [มีบั๊ก!] แก้ hasNextPage: page < totalPages
    │   └── sample-route.js       ← [ต้องทำ] โครง Router เปล่า
    ├── schemas/
    │   ├── common-schema.js      ← [พร้อมใช้] Zod helper พื้นฐาน
    │   └── sample-zod-schema.js  ← [ต้องแก้] ตัวอย่าง Schema (แก้ให้ตรงโจทย์)
    └── services/
        └── example-service.js    ← [ต้องทำ] ฟังก์ชัน CRUD 5 ตัว ยังว่างทั้งหมด
```

---

## 2. ขั้นตอนการทำตั้งแต่ได้ Template มา (Step 1 – 9)

### ขั้นที่ 1: เตรียมโปรเจกต์และเปลี่ยนรหัสนักศึกษา
1. เปลี่ยนรหัสนักศึกษาให้ตรงกับของตัวเองทุกจุด:
   - ชื่อโฟลเดอร์โปรเจกต์
   - `"name"` ใน `package.json`
   - ชื่อไฟล์ `src/app-for-<รหัสนักศึกษา>.js` และตัวแปร `const STUDENT_ID = ...` บรรทัดที่ 2
2. แนะนำให้เพิ่ม `scripts` ใน `package.json`:
   ```json
   "scripts": {
     "start": "node src/app-for-<รหัสนักศึกษา>.js",
     "dev": "node --watch src/app-for-<รหัสนักศึกษา>.js"
   }
   ```
3. หากยังไม่มี `node_modules` ให้รัน:
   ```bash
   npm install
   ```
   *(ถ้าโจทย์มีเรื่อง JWT Authentication/Authorization ให้ติดตั้งเพิ่ม: `npm install jose`)*

---

### ขั้นที่ 2: ตั้งค่าเชื่อมต่อฐานข้อมูลใน `.env`
ต้องตั้งค่าให้ครบ **ทั้ง 2 ชุด** เพราะ Prisma CLI (`prisma7.config.ts`) อ่าน `DATABASE_URL` ส่วน Express Runtime (`src/configs/prisma-client.js`) อ่าน `DB_*`:

```env
DATABASE_URL="mysql://<user>:<password>@localhost:3306/<db_name>"

DB_HOST=localhost
DB_PORT=3306
DB_USER=<user>
DB_PASSWORD=<password>
DB_NAME=<db_name>
```

> ตรวจสอบให้แน่ใจว่า MySQL/MariaDB Server เปิดทำงานอยู่ และนำเข้าไฟล์ `.sql` ของข้อสอบเรียบร้อยแล้ว

---

### ขั้นที่ 3: ดึงโครงสร้างฐานข้อมูลและสร้าง Prisma Client
```bash
npx prisma db pull      # ดึงตารางจาก MySQL มาสร้าง model ใน prisma/schema.prisma
npx prisma generate     # สร้าง Prisma Client ลง src/generated/prisma/
```
- เปิดดู `prisma/schema.prisma` เพื่อตรวจ:
  - ชื่อ `model` และชื่อฟิลด์ (`@map(...)`)
  - ชนิดข้อมูลของ ID (`BigInt` หรือ `Int` หรือ `String`)
  - ฟิลด์ที่เป็น `@unique`, `@default(...)`, `?` (nullable) และ Relation ระหว่างตาราง
- *(กรณีโจทย์ให้เขียน model เอง ให้เขียนใน `prisma/schema.prisma` แล้วรัน `npx prisma db push` หรือ `npx prisma migrate dev`)*
- **กฎเหล็ก:** แก้ `prisma/schema.prisma` เมื่อไหร่ ต้องรัน `npx prisma generate` ใหม่ทุกครั้ง!

---

### ขั้นที่ 4: แก้บั๊กและเช็กไฟล์พื้นฐานของ Template
1. เปิด `src/routes/api-response.js` บรรทัดที่ 37 แล้วแก้บั๊ก `hasNextPage`:
   ```js
   // ของเดิม (ผิด!)
   hasNextPage: page >= totalPages,

   // แก้เป็น (ถูก)
   hasNextPage: page < totalPages,
   ```
2. เปิด `src/middlewares/validate.js` บรรทัดที่ 15 เช็กว่าโจทย์กำหนดให้ Validation Error ส่ง HTTP Status **`400`** หรือ **`422`** (Template ตั้งไว้เป็น `400`)

---

### ขั้นที่ 5: เขียน Zod Validation Schemas (`src/schemas/`)
สร้างไฟล์ใหม่ตาม Resource ของโจทย์ (เช่น `src/schemas/<resource>-schema.js`) โดยดูแนวทางจาก `common-schema.js` และ `sample-zod-schema.js`:

- **Params Schema:** ใช้ `idParamsSchema` จาก `common-schema.js`
  - *ข้อควรระวัง:* `idSchema` แปลงเป็น `BigInt` ถ้า ID ใน DB เป็น `Int` ให้สร้างใหม่เป็น `z.coerce.number().int().positive()`
- **Create Schema:** ใช้ `z.strictObject({...})` เพื่อปฏิเสธฟิลด์แปลกปลอม (unknown keys)
  - ฟิลด์ที่มี `@default(...)` → `.optional()`
  - ฟิลด์ที่เป็น `Type?` ใน Prisma → `.nullable().optional()`
  - *ข้อควรระวัง:* `priceSchema` ใน `common-schema.js` รับเฉพาะ `string` หาก JSON Body ส่งเป็นตัวเลข (`199.5`) ให้ใช้ `z.number().min(0).max(99_999_999.99)` แทน
- **Update Schema:** ใช้ `nonEmptyPatch(createSchema)` (ทำให้ทุกฟิลด์เป็น optional และห้ามส่ง `{}` ว่างๆ) หรือใช้ `createSchema` ถ้า PUT บังคับส่งครบ
- **Query Schema:** อย่าลืม spread `...paginationFields` เข้าไปรวมกับฟิลด์ Filter / Sort:
  ```js
  export const itemQuerySchema = z.strictObject({
      ...paginationFields, // ได้ page (default 1) และ limit (default 10, max 50)
      name: text(50, 1).optional(),
      sortBy: z.enum(['id', 'name', 'price']).default('id'),
      order: z.enum(['asc', 'desc']).default('asc'),
  });
  ```

---

### ขั้นที่ 6: เขียน Service Layer (`src/services/`)
สร้างไฟล์ใหม่ตาม Resource (เช่น `src/services/<resource>-service.js`) โดย import `prisma` จาก `../configs/prisma-client.js` และ `AppError` จาก `../middlewares/error-handler.js`:

```js
import { prisma } from '../configs/prisma-client.js';
import { AppError } from '../middlewares/error-handler.js';

export async function getAllObjects(query) {
    const { page, limit, name, minPrice, maxPrice } = query;
    const where = {};
    if (name) where.name = { contains: name };
    if (minPrice !== undefined && maxPrice !== undefined) {
        where.price = { gte: minPrice, lte: maxPrice };
    }

    const [data, totalItems] = await Promise.all([
        prisma.products.findMany({
            where,
            skip: (page - 1) * limit,
            take: limit,
            orderBy: { id: 'asc' },
            // ใช้ include หรือ select ตามโจทย์กำหนด
        }),
        prisma.products.count({ where }),
    ]);

    return {
        data,
        pagination: { page, size: limit, totalItems }, // api-response ใช้ key ชื่อ size & totalItems
    };
}

export async function getObject(id) {
    const item = await prisma.products.findUnique({ where: { id } });
    if (!item) throw new AppError(404, `Not found with id ${id}`); // findUnique คืน null ไม่ throw เอง!
    return item;
}

export async function createObject(data) {
    return await prisma.products.create({ data });
}

export async function updateObject(id, data) {
    return await prisma.products.update({ where: { id }, data });
}

export async function removeObject(id) {
    return await prisma.products.delete({ where: { id } });
}
```

---

### ขั้นที่ 7: เขียน Route Layer (`src/routes/`)
สร้างไฟล์ใหม่ (เช่น `src/routes/<resource>-route.js`) โดยเรียงลำดับ Middleware ให้ถูกต้อง:

> **ลำดับ Middleware:** `authenticate` *(ถ้ามี)* → `authorize(...)` *(ถ้ามี)* → `requireJson` *(POST/PUT/PATCH)* → `validate(...)` → `handler`

```js
import express from 'express';
import httpStatus from 'http-status';
import { apiResponse } from './api-response.js';
import { validate, requireJson } from '../middlewares/validate.js';
import { idParamsSchema } from '../schemas/common-schema.js';
import {
    itemCreateSchema,
    itemUpdateSchema,
    itemQuerySchema,
} from '../schemas/item-schema.js';
import * as itemService from '../services/item-service.js';

const router = express.Router();

router.get('/', validate({ query: itemQuerySchema }), async (req, res) => {
    const { data, pagination } = await itemService.getAllObjects(res.locals.input.query);
    return apiResponse(res, data, pagination);
});

router.get('/:id', validate({ params: idParamsSchema }), async (req, res) => {
    const item = await itemService.getObject(res.locals.input.params.id);
    return apiResponse(res, item);
});

router.post('/', requireJson, validate({ body: itemCreateSchema }), async (req, res) => {
    const created = await itemService.createObject(res.locals.input.body);
    return apiResponse(res, created, null, httpStatus.CREATED); // 201
});

router.put(
    '/:id',
    requireJson,
    validate({ params: idParamsSchema, body: itemUpdateSchema }),
    async (req, res) => {
        const { id } = res.locals.input.params;
        const updated = await itemService.updateObject(id, res.locals.input.body);
        return apiResponse(res, updated);
    },
);

router.delete('/:id', validate({ params: idParamsSchema }), async (req, res) => {
    const deleted = await itemService.removeObject(res.locals.input.params.id);
    return apiResponse(res, deleted);
});

export default router;
```

- **ห้ามลืม:** อ่านข้อมูลจาก **`res.locals.input`** เสมอ (ห้ามอ่านจาก `req.body` / `req.params` / `req.query` ตรงๆ)
- **Express 5:** ดัก error จาก `async` route handler แล้วส่งต่อให้ `errorHandler` อัตโนมัติ ไม่ต้องครอบ `try/catch`

---

### ขั้นที่ 8: ผูก Route และ Error Handler ในไฟล์ App หลัก (`src/app-for-<รหัสนักศึกษา>.js`)
```js
import express from 'express';
import itemRoute from './routes/item-route.js';
import { AppError, errorHandler } from './middlewares/error-handler.js';

const STUDENT_ID = 6812346789; // ← เปลี่ยนเป็นรหัสนักศึกษาจริง

const app = express();
app.use(express.json());

// แปลง BigInt เป็น String เวลาส่ง JSON (ห้ามลบ!)
app.set('json replacer', (key, value) =>
    typeof value === 'bigint' ? value.toString() : value,
);

app.use((req, res, next) => {
    res.on('close', () => {
        console.log('REQUEST METHOD:', req.method);
        console.log('REQUEST PATH:', req.path);
    });
    next();
});

// 1. ผูก Routes (ระวังคอมเมนต์เดิมใน template เขียน appForId แต่ตัวแปรจริงชื่อ app)
app.use('/api/items', itemRoute);

// 2. (แนะนำ) ดัก Route ที่ไม่มีอยู่จริง
app.use((req, res, next) => {
    next(new AppError(404, `Route ${req.method} ${req.originalUrl} not found`));
});

// 3. ผูก Error Handler ล่างสุดเสมอ! (แปลง AppError และ P2002/P2003/P2025)
app.use(errorHandler);

app.listen(3000, () => {
    console.log(`Final Exam API for ${STUDENT_ID} listening on port 3000`);
});
```

---

### ขั้นที่ 9: รันเซิร์ฟเวอร์และทดสอบครบทุกกรณี
```bash
node src/app-for-<รหัสนักศึกษา>.js
```
ทดสอบยิง Request ผ่าน Postman / Thunder Client / REST Client ให้ครบทั้ง Happy Path และ Error Cases

---

## 3. สรุปการทำงานของ Zod & `validate.js`

### ไฟล์ `src/middlewares/validate.js`
1. **`validate(locations)`**:
   - สร้าง schema ด้วย `z.object(locations)` และตรวจ `body`, `params`, `query` ด้วย `schema.safeParseAsync(...)`
   - **ไม่ผ่าน** → ตอบ `400` (`VALIDATION_FAILED`) พร้อม `errors: [{ field, message }]`
   - **ผ่าน** → เก็บค่าที่ตรวจ + แปลงชนิดแล้วไว้ใน **`res.locals.input`** แล้วเรียก `next()`
2. **`requireJson(req, res, next)`**:
   - เช็ก `req.is('application/json')` ถ้าไม่ใช่ตอบ **`415 UNSUPPORTED_MEDIA_TYPE`**

### Helper ที่เตรียมไว้ใน `src/schemas/common-schema.js`
| Helper | หน้าที่ |
| :--- | :--- |
| `idSchema` / `idParamsSchema` | รับตัวเลขบวก (String หรือ Number) → แปลงเป็น `BigInt` |
| `text(max, min = 1)` | ตรวจ String + `.trim()` + เช็กความยาว |
| `capitalText` | ตัวพิมพ์ใหญ่ A–Z พอดี 3 ตัวอักษร (`/^[A-Z]{3}$/`) |
| `priceSchema` | รับ String ราคาไม่ติดลบ ทศนิยม ≤ 2 ตำแหน่ง → แปลงเป็น `Number` |
| `dateSchema` | `z.iso.date()` (`YYYY-MM-DD`) ปี `2000..ปัจจุบัน` → แปลงเป็น `Date` |
| `paginationFields` | `page` (default `1`) และ `limit` (default `10`, max `50`) |
| `booleanQuery` | `'true'` / `'false'` → `Boolean` |
| `nonEmptyPatch(schema)` | แปลงทุกฟิลด์เป็น optional และบังคับส่งมาอย่างน้อย 1 ฟิลด์ |

### คำสั่ง Zod สำคัญที่ต้องจำ
- `z.object()` (ผ่านแล้วตัดฟิลด์เกินทิ้ง) vs **`z.strictObject()`** (ปฏิเสธฟิลด์เกินทันที)
- `.optional()` (`T | undefined`) vs `.nullable()` (`T | null`) vs `.nullish()` (`T | null | undefined`)
- `.refine(fn, opts)` → เขียนกฎตรวจข้ามฟิลด์ (เช่น ต้องส่งทั้ง `minPrice` และ `maxPrice`)
- `.transform(fn)` → แปลง/ปรับค่าหลังผ่าน validation (เช่น สลับ `minPrice`/`maxPrice`)
- `.pipe(schema)` → ส่งค่าที่แปลงแล้วไปตรวจต่อด้วยอีก Schema หนึ่ง

---

## 4. จุดกับดัก & บั๊กใน Template (เช็กทุกข้อ!)

1. **บั๊ก `hasNextPage` กลับด้าน** ใน `src/routes/api-response.js` → แก้ `page >= totalPages` เป็น **`page < totalPages`**
2. **ยังไม่ได้ผูก `errorHandler`** ใน `src/app-for-6812346789.js` → ต้องเพิ่ม `app.use(errorHandler)` ไว้ล่างสุด
3. **`.env` มี 2 ชุดตัวแปร** → ต้องใส่ครบทั้ง `DATABASE_URL` และ `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`
4. **ชนิด ID (`BigInt` vs `Int`)** → เช็กใน `schema.prisma` ก่อนใช้ `idSchema` (ถ้าเป็น `Int` ต้องแปลงเป็น `Number`)
5. **`priceSchema` รับเฉพาะ String** → ถ้า body ส่งราคาเป็น JSON number ต้องปรับ Schema ให้รองรับ `number`
6. **Status Code ของ Validation** → `validate.js` ส่ง `400` ให้เช็กโจทย์ว่าต้องการ `400` หรือ `422`
7. **Prisma Error Codes ที่ `errorHandler` แปลงให้แล้ว**:
   - `P2002` → `409 UNIQUE_CONFLICT` (ค่า Unique ซ้ำ)
   - `P2003` → `409 RELATION_CONFLICT` (FK ไม่ถูกต้อง / ลบข้อมูลที่ถูกอ้างอิงอยู่)
   - `P2025` → `404 NOT_FOUND` (ไม่พบแถวที่จะ `update`/`delete`)

---

## 5. Checklist ทดสอบก่อนส่งข้อสอบ

- [ ] เปลี่ยนรหัสนักศึกษาครบทุกจุด (โฟลเดอร์ / `package.json` / `app-for-xxx.js` / `STUDENT_ID`)
- [ ] ตั้งค่า `.env` ครบทั้ง `DATABASE_URL` และ `DB_*`
- [ ] รัน `npx prisma db pull` และ `npx prisma generate` แล้ว
- [ ] แก้ `hasNextPage: page < totalPages` ใน `api-response.js` แล้ว
- [ ] ผูก Route และ `app.use(errorHandler)` ใน `app-for-xxx.js` แล้ว
- [ ] ทุก Route อ่านค่าจาก `res.locals.input`
- [ ] ทดสอบ `GET /` (ปกติ + pagination + filter + sort) → `200`
- [ ] ทดสอบ `GET /:id` (มี → `200` / ไม่มี → `404` / id ผิดรูป → `400`/`422`)
- [ ] ทดสอบ `POST /` (สำเร็จ → `201` / ฟิลด์ผิดหรือฟิลด์เกิน → `400`/`422` / ซ้ำ unique → `409` / ไม่ใช่ JSON → `415`)
- [ ] ทดสอบ `PUT` / `PATCH /:id` (สำเร็จ → `200` / body ว่าง → error / ไม่มี id → `404`)
- [ ] ทดสอบ `DELETE /:id` (สำเร็จ → `200`/`204` / ไม่มี id → `404` / ติด FK → `409`)
