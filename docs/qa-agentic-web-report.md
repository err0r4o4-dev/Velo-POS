# รายงานผล QA อัตโนมัติ — smartPOS (Web Application)

## 1. Executive summary

ดำเนินการตรวจ source → บันทึกขอบเขต → ส่งต่อ QA → สร้าง tests → รัน → วิเคราะห์ → แก้เฉพาะ test harness → รันซ้ำและ regression แล้ว

| รายการ                | ผลที่ยืนยันได้                                                                                                                                                          |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| เอกสารขอบเขต          | สร้าง `docs/qa-handoff-scope.md` ด้วย `write_file` แล้ว มี route/feature map และ TC WEB-01–25                                                                           |
| การส่งต่อ             | เรียก `handoff_to_qa` ทันทีหลังบันทึก scope; QA ดำเนินการต่อใน thread เดิมจริง                                                                                          |
| Playwright spec ใหม่  | สร้าง `tests/qa-agentic-web.spec.ts` ด้วย `write_file`; เขียน 23 browser scenarios โดยนับ anonymous-path parameterization เป็น 5 กรณี                                   |
| Playwright execution  | รัน target ตามคำขอ 2 ครั้ง ทั้งสองครั้ง exit status **1**, `Error: No tests found.`; **Blocked / ไม่มี browser test ถูก execute** ไม่ใช่ E2E Pass                       |
| Vitest fallback ใหม่  | สร้าง `apps/web/src/qa-agentic-web.test.tsx`; รอบแรก **37 Pass / 4 Fail**, แก้ selector/test harness แล้วรอบล่าสุด **41 Pass / 0 Fail / 0 Skip**, exit สำเร็จ           |
| Regression ที่มีอยู่  | รันเฉพาะ 5 ไฟล์ที่เกี่ยวข้องเพิ่มเติม: AuthPages 4, TableQRPage 15, MerchantPricingPage 4, CheckoutPage 8, Receipt 6 = **37 Pass / 0 Fail**                             |
| รวมผลล่าสุดแยกตามไฟล์ | **78 กรณีผ่าน จาก 6 ไฟล์ Vitest** (41 ใหม่ + 37 regression); ไม่บวกการ rerun เป็นกรณีเพิ่ม                                                                              |
| ขอบเขตที่ไม่รับรอง    | ไม่ได้รับรอง browser rendering, responsive, router ทั้งแอป, live API/database, provider/payment จริง, production readiness หรือทุกฟีเจอร์ใน scope                       |
| การเปลี่ยนแปลง        | สร้างเฉพาะ docs/test files ของงานนี้ และปรับเฉพาะ tests ที่เพิ่งสร้าง ไม่แก้ application code/config ไม่ลบไฟล์เดิม ไม่ติดตั้ง dependency ไม่เริ่ม service/รัน migration |

**คำตัดสิน:** ขอบเขต frontend component/integration ที่ทดสอบผ่านตาม fixture แต่ **browser E2E ยังถูกบล็อกที่ test discovery** ห้ามแปลผล Vitest ผ่านว่าได้ทดสอบหน้าเว็บใน browser แล้ว

## 2. สิ่งที่ตรวจจริงและแนวทางทดสอบ

### 2.1 Source และเส้นทางจริง

อ่าน `playwright.config.ts`, router/routes/route-pages, access/session/organization/workspace gates และหน้าจริงใน `apps/web/src` ตามรายละเอียดใน [qa-handoff-scope.md](qa-handoff-scope.md) และอ่านเพิ่มในขั้น QA:

- API clients/contracts: `lib/api.ts`, `lib/storefront-api.ts`, `lib/organization-api.ts`, `lib/store-mode.ts`
- Providers/guards: `app/AuthProvider.tsx`, `OrganizationProvider.tsx`, `ProtectedRoute.tsx`, `language.tsx`, `features/organization/OrganizationGate.tsx`, `MFARequiredState.tsx`
- UI/helpers: `features/auth/GoogleAuth.tsx`, `VerificationFlow.tsx`, `features/landing/LandingShopCard.tsx`, `LandingHeader.tsx`, `features/restaurant/TableMenuLayout.tsx`, `features/storefront/shop-cart.ts`, `shop-favorites.ts`, `shop-feedback.tsx`, `shop-payment.ts`, `ShopCategoryNavigation.tsx`, `layouts/LoginLayout.tsx`, `StorefrontLayout.tsx`, `components/ui/primitives.tsx`, `components/feedback/feedback.ts`
- ตรวจ source ของหน้า search/directory/catalog/cart/tracking, auth/reset, QR, FAQ, pricing รวมทั้ง i18n `auth`, `landing`, `storefront`, `restaurant`, `help`, `system` เพื่อใช้ชื่อปุ่มและข้อความจริง
- อ่าน existing test files ที่ใช้เทียบและรัน regression ในหัวข้อ 5 ไม่แก้ไฟล์เหล่านั้น

ข้อค้นพบจาก source:

1. Canonical management paths ปัจจุบันคือ `/dashboard`, `/orders`, `/kitchen`, `/menu`, `/settings`; รายการใน README/ไดเรกทอรี feature เก่าไม่เท่ากับ routes ที่ใช้งานจริง
2. `access.ts` และ `OrganizationGate` เป็น OWNER-only; non-OWNER ถูกปฏิเสธแม้ fixture มี permission ที่ต้องการ
3. `/pos` redirect ไป `/orders`; POS recovery อยู่ `/pos/recovery` ส่วน shifts/checkout ใช้ `/pos/...` ตาม router
4. Public store มี cart/checkout/tracking, QR/table session, payment/delivery branches จริงใน source แต่การมี UI ไม่พิสูจน์ว่า integration ของ provider/database พร้อม

### 2.2 ประเภทหลักฐาน

**Playwright ที่เขียน:** ใช้ `page.goto` เปิด document ของแอปจริงตาม `baseURL`, กรอก/คลิก/ตรวจ DOM และ URL; intercept เฉพาะ API ด้วย synthetic fixtures และ block external services ไม่ใช้ `page.setContent` หรือ HTML จำลองแทนเว็บ แต่ยัง **ไม่ถูก discover/execute** ทั้ง 23 กรณี

**Vitest fallback ที่รัน:** React components/pages จริง + Testing Library + JSDOM + React Query + AuthProvider/OrganizationProvider/RequireSession/OrganizationGate/LanguageProvider จริง ใช้ `fetch` stub คืน JSON envelopes สังเคราะห์ ทำให้ API clients และ state transitions ฝั่ง frontend ทำงานจริงภายใน test

- ไม่ mock component/guard ที่เป็นเป้าหมาย และไม่ mock API client functions ในไฟล์ใหม่
- ใช้ MemoryRouter ประกอบ routes สำหรับแต่ละหน้า; กรณี reset-token ใช้ BrowserRouter กับ history ของ JSDOM ไม่ได้ mount production `createBrowserRouter` ทั้งแอป
- Outlet ใน guard tests เป็น probe เพื่อยืนยันอนุญาต/ปฏิเสธ ไม่ได้อ้างว่าโหลด Orders/POS business page ทั้งหน้าแล้ว
- Reset/query caches/storage แยกแต่ละ test; request ที่ไม่อยู่ใน fixture ถูกนับเป็น unexpected และตรวจว่าต้องไม่มีทุกครั้ง ไม่มี request หลุดไป backend จริง
- Fixture ใช้ข้อมูลสังเคราะห์ ไม่ส่งอีเมล ไม่สร้างบัญชี ไม่เรียก provider ไม่ขอ credentials ไม่ใช้ customer/table/tracking token จริง
- JSDOM ไม่พิสูจน์ CSS layout, browser accessibility tree เต็มรูปแบบ, native browser validation ทุกกรณี, browser refresh จริง หรือ cross-browser behavior; remount/persistence ในตารางต้องตีความตามนี้

## 3. ผลการรันจริงทุกครั้ง

ตารางนี้ถอดจาก output ของ `run_test` ไม่ใช่ตัวเลขที่คาดหวัง

| Run | Runner / target                                                             | cwd                 | ผล/exit                                       | Tests Pass / Fail / Skip                          | Duration ที่ runner รายงาน |
| --- | --------------------------------------------------------------------------- | ------------------- | --------------------------------------------- | ------------------------------------------------- | -------------------------- |
| 1   | `playwright` → `tests/qa-agentic-web.spec.ts`                               | project root (`""`) | **Blocked**, exit 1: `Error: No tests found.` | 0 executed; runner ไม่รายงาน count เป็น test list | ไม่รายงาน                  |
| 2   | `vitest` → `src/qa-agentic-web.test.tsx`                                    | `apps/web`          | **Fail**, exit 1                              | **37 / 4 / 0** รวม 41; 1 test file failed         | **11.93s** (tests 5700ms)  |
| 3   | `vitest` → `src/qa-agentic-web.test.tsx`                                    | `apps/web`          | **Pass**, tool สำเร็จ ไม่มี nonzero exit      | **41 / 0 / 0**; 1 file passed                     | **9.88s** (tests 5295ms)   |
| 4   | `playwright` → `tests/qa-agentic-web.spec.ts` หลังปรับ fixture ตาม contract | project root (`""`) | **Blocked**, exit 1: `Error: No tests found.` | 0 executed; ไม่มี browser test result             | ไม่รายงาน                  |
| 5   | `vitest` → `src/features/auth/AuthPages.test.tsx`                           | `apps/web`          | **Pass**, tool สำเร็จ                         | **4 / 0 / 0**                                     | **2.88s**                  |
| 6   | `vitest` → `src/features/restaurant/TableQRPage.test.tsx`                   | `apps/web`          | **Pass**, tool สำเร็จ                         | **15 / 0 / 0**                                    | **6.78s**                  |
| 7   | `vitest` → `src/features/landing/MerchantPricingPage.test.tsx`              | `apps/web`          | **Pass**, tool สำเร็จ                         | **4 / 0 / 0**                                     | **3.35s**                  |
| 8   | `vitest` → `src/features/pos/CheckoutPage.test.tsx`                         | `apps/web`          | **Pass**, tool สำเร็จ                         | **8 / 0 / 0**                                     | **2.51s**                  |
| 9   | `vitest` → `src/features/pos/Receipt.test.tsx`                              | `apps/web`          | **Pass**, tool สำเร็จ                         | **6 / 0 / 0**                                     | **2.45s**                  |

Vitest output ระบุเวอร์ชัน **v5.0.3**; รันบน project root ที่ output แสดงเป็น Windows path ไม่มีการติดตั้ง runtime/dependency เพิ่ม ไม่มีการรัน full repository suite, typecheck, lint, Go API integration หรือ API E2E ในงานนี้

### 3.1 Playwright blocker — จำแนกให้ถูกจุด

- Config ระบุ `testDir: './tests/e2e'` ขณะที่ไฟล์ตามที่ผู้ใช้กำหนดคือ `tests/qa-agentic-web.spec.ts` นอก testDir
- เรียก `run_test` ด้วย runner/target/cwd ตามคำขอทั้งสองครั้งแล้ว ผลตรงกัน: `No tests found`, exit 1
- นี่คือ **discovery/config-scope mismatch** ไม่ใช่ UI assertion fail และยังไม่มีหลักฐานว่าตัว browser หรือ service ที่ `127.0.0.1:8088` เสีย เพราะ execution ไม่ถึงขั้นนั้น
- Config ไม่มี `webServer`; origin ต้องพร้อมก่อน browser run ในอนาคต แต่รอบนี้ไม่ได้ start/stop service หรือตรวจความพร้อม origin ผ่าน browser
- ไม่แก้ config ไม่ย้าย/คัดลอก spec เข้า tests/e2e ไม่ใช้ alternate config หรือ target แอบเปลี่ยนขอบเขต
- ไม่มี screenshot/trace ใหม่จาก browser test ที่ยืนยันได้ ผลเก่าใน `playwright-report/` หรือ `test-results/` ไม่ได้ถูกนำมาอ้างว่าเป็นผลรอบนี้

### 3.2 Vitest รอบแรก 4 failures และการแก้

| กรณี                                  | ผลแรกที่พบจริง                                         | สาเหตุ                                                                 | การแก้เฉพาะไฟล์ทดสอบใหม่                                                                                             | ผล rerun |
| ------------------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------- |
| WEB-02 search/sort/clear              | Fail: `Found multiple elements with the role "status"` | Probe ใช้ `<output>` ซึ่งมี implicit status role ชนกับสถานะจริงของหน้า | เปลี่ยน route/session probes เป็น `<span aria-label=...>`; ใช้ข้อความ empty state จริง `No stores match your search` | Pass     |
| WEB-21 restaurant/token ผิดรูปแบบ     | Fail: selector status พบหลาย element                   | Probe status role เหมือนข้างต้น                                        | เปลี่ยน probe ไม่แตะ application status                                                                              | Pass     |
| WEB-21 valid restaurant แต่ token ผิด | Fail: selector status พบหลาย element                   | สาเหตุเดียวกัน                                                         | เปลี่ยน probe                                                                                                        | Pass     |
| WEB-21b resolve 404                   | Fail: selector status พบหลาย element                   | Probe ชน; query ควรรอ invalid state ไม่จับ loading state               | ใช้ข้อความ invalid QR เต็มประโยคแล้ว assert role status                                                              | Pass     |

Failures เหล่านี้เป็น **test-harness/selector defects** ไม่ใช่หลักฐาน product bug เพราะ output แสดงข้อความแอปตามที่คาดแล้ว แต่ query กำกวม ไม่มีการลบ test/skip/ปรับ application เพื่อให้ผ่าน

ปรับ Playwright spec หลังอ่าน contract เพิ่มด้วย: ใช้ `payment_mode: 'off'` และ settings fields ที่มีจริง แทน field เก่า; ไม่ยืนยันว่า quote ต้องเรียกครั้งเดียวเมื่อ checkout remount สามารถ revalidate ได้ (ยัง assert payload และไม่มี order mutation ในกรณีไม่เลือก payment) เป็นการปรับตาม source ไม่ใช่การอ้างว่า browser ทดสอบผ่านแล้ว

## 4. ตาราง Test Cases — ชุดใหม่ที่ execute จริง 41 กรณี

หลักฐานทุกแถวคือชื่อ test ที่ขึ้นต้นด้วย WEB-ID ใน `apps/web/src/qa-agentic-web.test.tsx` และ Run 3 ที่รายงาน `41 passed (41)`; ผลเป็น **Vitest/JSDOM frontend integration** เท่านั้น

| ลำดับ / TC                 | ขั้นตอน/Scenario                                   | Expected                                           | Actual จากรอบล่าสุด                                                        | ผล                             |
| -------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------ |
| 1 · WEB-01/text            | ค้นหาจาก Landing ด้วยข้อความมีช่องว่าง             | Trim ก่อนนำทาง `/shop?q=...` และ input ปลายทางตรง  | Query เป็น `QA Agentic`, path `/shop`, input ตรง                           | Pass                           |
| 2 · WEB-01/Thai            | ค้นหาข้อความภาษาไทย                                | Unicode query ไม่เสียและ trim                      | Query/input เป็นคำไทยตาม fixture                                           | Pass                           |
| 3 · WEB-01/blank           | Submit ช่องว่างล้วน                                | ไป `/shop` ไม่มี q                                 | ไม่มี q และ input ว่าง                                                     | Pass                           |
| 4 · WEB-02/open            | เปิด/ปิด filter ร้านเปิด                           | Pressed state, query, รายการสอดคล้อง               | `filter=open`, ร้านปิดหาย; กดซ้ำกลับมา                                     | Pass                           |
| 5 · WEB-02/sort-clear      | พิมพ์คำที่ไม่พบ เลือก sort/open แล้ว Clear         | Empty state, ล้าง sort/filter แต่เก็บคำค้นตามโค้ด  | ข้อความ no-match ถูก, query คงอยู่, sort/filter ถูกล้าง                    | Pass (รอบแรก Fail จาก harness) |
| 6 · WEB-03/favorite        | บันทึกร้านโปรด unmount/remount แล้ว filter         | Persist storage และแสดงเฉพาะ favorite              | Storage มี slug, pressed คืนมา, ร้านอื่นไม่แสดง                            | Pass                           |
| 7 · WEB-05/directory-retry | Directory API 503 แล้ว Retry                       | Alert → กด retry → รายการสำเร็จ                    | 2 attempts, store link แสดง, alert หาย                                     | Pass                           |
| 8 · WEB-04/catalog-add     | เปลี่ยนจำนวนเมนูเป็น 2 แล้ว Add                    | Cart มี variant/จำนวน/ราคาและผลเพิ่ม               | Storage `2.000`, ราคา `12.50`, status มีชื่อเมนู                           | Pass                           |
| 9 · WEB-05/catalog-closed  | โหลดร้านไม่รับออเดอร์                              | Add/quantity disabled ไม่แก้ cart                  | Controls disabled, ไม่มี cart entry                                        | Pass                           |
| 10 · WEB-06a/empty         | เปิด cart ว่าง                                     | Empty heading/link และไม่มี submit                 | Heading/link ถูก ไม่มีปุ่มยืนยัน                                           | Pass                           |
| 11 · WEB-06b/quantity      | เพิ่มจำนวน remount ลดและลบสินค้า                   | Persist quantity และ empty เมื่อ remove            | `1→2→remount 2→1→[]`, UI ตรง                                               | Pass                           |
| 12 · WEB-07/quote          | Cart → review quote จาก API fixture                | ใช้ยอด server, required phone, payment ยังไม่เลือก | Heading `฿13.00`, phone required, confirm disabled, ไม่มี order POST       | Pass                           |
| 13 · WEB-08/delivery       | ร้านไม่มี delivery                                 | ทางเลือก disabled พร้อมคำอธิบาย                    | Delivery disabled และ accessible description ตรง                           | Pass                           |
| 14 · WEB-05b/cart-closed   | Cart ของร้านที่พักรับออเดอร์                       | ไม่ quote/submit                                   | Review disabled, quote/order POST เป็น 0                                   | Pass                           |
| 15 · WEB-09/no-token       | เปิด tracking ไม่มี fragment                       | แสดง incomplete และไม่ขอ private data              | Alert incomplete, track POST เป็น 0                                        | Pass                           |
| 16 · WEB-09/bad-token      | เปิด tracking token ผิดรูปแบบ                      | เหมือนข้อ 15                                       | Alert และไม่มี track POST                                                  | Pass                           |
| 17 · WEB-11a/password      | Login toggle show/hide + ตรวจ links                | Required/type/value/link ถูก และ toggle ไม่ submit | Text/password เปลี่ยน ค่าคงอยู่ links ถูก login POST เป็น 0                | Pass                           |
| 18 · WEB-11b/email         | กรอก email ผิดรูปแบบแล้ว click submit              | Constraint ไม่ผ่านและไม่ login                     | `validity.typeMismatch=true`, login POST เป็น 0 ใน JSDOM                   | Pass                           |
| 19 · WEB-11c/pending       | Login ค้าง response แล้ว submit ซ้ำ จากนั้นตอบ 401 | Fields locked, request เดียว, recoverable error    | Disabled, 1 POST, error check-email/password, กลับมา enabled และเก็บ email | Pass                           |
| 20 · WEB-12a/mismatch      | สมัครโดย passwords ไม่ตรง                          | Alert และไม่ register POST                         | `Passwords do not match`, 0 POST                                           | Pass                           |
| 21 · WEB-12b/limits        | ตรวจ attributes ของฟอร์มสมัคร                      | Required, minLength12/maxLength128/new-password    | Attributes ตรง; ไม่อ้าง Unicode-byte validation ของ backend                | Pass                           |
| 22 · WEB-13a/missing-token | Reset ไม่มี token                                  | Alert, fields/submit disabled, link ขอใหม่         | ครบตาม expected, 0 reset POST                                              | Pass                           |
| 23 · WEB-13b/scrub         | Reset ด้วย synthetic token ใน URL แล้วส่งรหัสใหม่  | ลบ token ออกจาก history แต่ส่ง payload ถูก         | URL ไม่มี token, 1 POST ด้วยค่าเดิม, แสดง sign-in-again link               | Pass                           |
| 24 · WEB-13c/recovery      | ส่ง forgot-password ด้วยอีเมลสังเคราะห์            | Request เดียวและข้อความไม่เปิดเผยการมีบัญชี        | 1 POST payload ตรง, account-neutral response, ไม่มี alert                  | Pass                           |
| 25 · WEB-14/workspace      | Anonymous ผ่าน RequireSession ที่ `/workspace`     | ไป login ไม่แสดง protected                         | Heading login/path ถูก, ไม่มี protected หรือองค์กร request                 | Pass                           |
| 26 · WEB-14/account        | Anonymous ที่ `/account`                           | เหมือนข้อ 25                                       | Redirect/login ถูก                                                         | Pass                           |
| 27 · WEB-14/pos            | Anonymous ที่ `/pos/recovery`                      | เหมือนข้อ 25                                       | Redirect/login ถูก                                                         | Pass                           |
| 28 · WEB-15a/unverified    | Session ยังไม่ verify email                        | ไป verification ไม่แสดง protected                  | `/verify-email?returnTo=%2Faccount`, destination ถูก                       | Pass                           |
| 29 · WEB-15b/role          | Membership MANAGER แม้มี permission                | OWNER-only gate ต้องปฏิเสธ                         | `/403` และ restricted heading, ไม่มี protected                             | Pass                           |
| 30 · WEB-15c/permission    | OWNER ไม่มี online_orders.read                     | ปฏิเสธ                                             | Restricted heading ไม่มี protected                                         | Pass                           |
| 31 · WEB-15d/allowed       | Verified OWNER มี permission                       | ผ่าน guarded outlet                                | Protected probe แสดง path เดิม, context fetch 1 ครั้ง                      | Pass                           |
| 32 · WEB-15e/MFA           | Organizations API ตอบ MFA_REQUIRED                 | ไป security ไม่เปิด protected                      | `/security`, MFA destination probe แสดง                                    | Pass                           |
| 33 · WEB-21/bad-ID         | UUID/token ผิดรูปแบบ                               | Invalid และไม่ resolve                             | Invalid status, resolve POST เป็น 0                                        | Pass (รอบแรก Fail จาก harness) |
| 34 · WEB-21/bad-token      | UUID ถูก แต่ token ผิดรูปแบบ                       | Invalid และไม่ resolve                             | Invalid status, resolve POST เป็น 0                                        | Pass (รอบแรก Fail จาก harness) |
| 35 · WEB-21b/not-found     | UUID/token รูปแบบถูก แต่ resolve 404               | Invalid status ไม่เป็น server retry error          | Invalid status หลัง 1 resolve, ไม่มี alert                                 | Pass (รอบแรก Fail จาก harness) |
| 36 · WEB-21c/retry         | Resolve 503 แล้วกด retry ตอบ table                 | Error ก่อน แล้วแสดงโต๊ะเมื่อสำเร็จ                 | Payload org/token ตรง, 2 attempts, heading โต๊ะ, alert หาย                 | Pass                           |
| 37 · WEB-22a/FAQ           | กดเปิด/ปิดคำถามใน FaqPage                          | aria-expanded และ answer region สลับ               | false→true พร้อมคำตอบ→false และ region หาย                                 | Pass                           |
| 38 · WEB-22b/404           | Render SystemPage ปกติ                             | Not-found heading, 404, workspace link             | ครบตาม expected                                                            | Pass                           |
| 39 · WEB-22b/403           | Render SystemPage forbidden                        | Restricted heading, 403, workspace link            | ครบตาม expected                                                            | Pass                           |
| 40 · WEB-23/pricing        | Monthly→yearly→monthly                             | ราคากับ CTA query สัมพันธ์กัน                      | `490→390→490`, billing ใน Pro CTA เปลี่ยน, ไม่มี mutation                  | Pass                           |
| 41 · WEB-24/language       | Login EN→TH แล้ว remount provider อ่าน storage     | html/lang/labels/storage ถูกและ persist            | `lang=th`, heading ไทยและ storage th หลัง remount                          | Pass                           |

ข้อจำกัดของชื่อกรณี: คำว่า persist/remount ใน Vitest ไม่ใช่การ refresh browser จริง; guard cases ทดสอบ guard chain จริงใน harness ไม่พิสูจน์ production router wiring ทั้งหมด; SystemPage cases ไม่ใช่การเดิน unknown URL ผ่าน production router (ส่วนนั้นอยู่ใน Playwright ที่ blocked)

## 5. Regression ที่รันเพิ่มเติมจริง — 37 กรณี

ไฟล์เหล่านี้มีอยู่ก่อน ไม่แก้ไข ไม่ใช้ผลเก่ามาอ้างแทนการรันใหม่

| ไฟล์ / Run                                              | กรณีที่ครอบคลุมจาก source ที่อ่าน                                                                                                                                                                                                                                                                                                                            | Pass / Fail | ขอบเขตหลักฐาน                                                                                                       |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------- | ------------------------------------------------------------------------------------------------------------------- |
| `features/auth/AuthPages.test.tsx` · Run 5              | 4: layout/links, password toggle+sign-in error, reset-token scrubbing/payload, register mismatch                                                                                                                                                                                                                                                             | **4 / 0**   | Component tests, auth/API boundary mocks                                                                            |
| `features/restaurant/TableQRPage.test.tsx` · Run 6      | 15: scan/menu/detail dialog/skip focus, table cart/exact totals, category/search/list, เปลี่ยนโต๊ะล้าง selection, incomplete restaurant, invalid QR, rejected QR, retry+empty, footer links, staff view/remove/empty, table quote+cash order, PromptPay test dispatch, session cart persistence/isolation, my-orders panel, required modifiers/quote choices | **15 / 0**  | Component tests, storefront/payment functions mocked; กรณี PromptPay **ไม่ใช่จ่ายเงินจริงหรือ provider acceptance** |
| `features/landing/MerchantPricingPage.test.tsx` · Run 7 | 4: แผน/ราคา/monthly-yearly, เจ้าของมีร้านไป workspace, single-store ไม่ให้สร้างร้าน, pricing FAQ+English                                                                                                                                                                                                                                                     | **4 / 0**   | Component tests, auth/store-status fixtures                                                                         |
| `features/pos/CheckoutPage.test.tsx` · Run 8            | 8: pending-state load fail/retry เก็บ cash input, 4 invalid cart/item-policy combinations, 3 payment-recovery states AWAITING_PAYMENT/CONFIRMED/RECONCILIATION_REQUIRED                                                                                                                                                                                      | **8 / 0**   | POS context/API และ pricing/loyalty children mocked; ไม่ post sale/stock จริง                                       |
| `features/pos/Receipt.test.tsx` · Run 9                 | 6: historical gross/discount, zero payable, exchange credit, saved exact totals/change, paper width, escape untrusted product text                                                                                                                                                                                                                           | **6 / 0**   | Receipt rendering เท่านั้น ไม่รับรองอุปกรณ์ printer จริง                                                            |

เมื่อนับผลล่าสุดจากไฟล์ใหม่และ regression: **41 + 4 + 15 + 4 + 8 + 6 = 78 Pass**, ไม่รวมผล Run 2 ซ้ำ และไม่นับ browser cases ที่ยังไม่ได้ execute

## 6. Playwright cases ที่สร้างไว้แต่ถูกบล็อกทั้งหมด

`tests/qa-agentic-web.spec.ts` มี **23 scenarios ที่เขียนไว้** ไม่ใช่จำนวนที่ runner discover: home trim/Thai และ whitespace (2), directory open (1), favorite/reload (1), empty/persistent cart (2), quote review (1), private tracking/legacy redirect (2), login visibility/required (2), registration mismatch (1), missing reset token (1), anonymous routes 5 paths (5), invalid table/retry (2), FAQ/not-found (2), language/reload (1)

| TC กลุ่ม        | Expected เมื่อเปิด browser ได้                            | Actual รอบนี้                       | สถานะ       |
| --------------- | --------------------------------------------------------- | ----------------------------------- | ----------- |
| WEB-01/02/03    | Navigation/query/filter/favorite และ browser reload       | Discovery ไม่พบ spec ไม่ถึง browser | **Blocked** |
| WEB-06/07       | Cart/quote/required/payment state บนหน้าแอปจริง           | เช่นเดียวกัน                        | **Blocked** |
| WEB-09          | Private tracking และ legacy redirect รักษา query/fragment | เช่นเดียวกัน                        | **Blocked** |
| WEB-11/12/13/14 | Native browser form/links/session gates                   | เช่นเดียวกัน                        | **Blocked** |
| WEB-21/22/24    | QR retry, FAQ, unknown path, language reload              | เช่นเดียวกัน                        | **Blocked** |

ไม่ลดความสำคัญของ blocker ด้วยการเปลี่ยน target/ย้ายไฟล์ หรือเปลี่ยนผลเป็น Skipped/Passed; spec นี้ยังต้องทวนและรันใน browser จริงเมื่อวิธี discovery ที่ได้รับอนุญาตพร้อม

## 7. Findings, coverage gaps และสิ่งที่ควรทำต่อ

### Findings ที่มีหลักฐาน

| รหัส        | ประเภท                        | Finding                                                                       | ผลกระทบ/การดำเนินการ                                                              |
| ----------- | ----------------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| QA-BLOCK-01 | Test discovery/config scope   | spec ตามคำขออยู่นอก `testDir`; Playwright exit1 `No tests found` ทั้งสองครั้ง | Browser E2E ไม่ execute; ห้ามรับรองหน้าเว็บจริงจากรอบนี้ คง config เดิมตามข้อห้าม |
| QA-TEST-01  | Test harness defect — แก้แล้ว | `<output>` probes ชน role=status ทำให้ 4 tests fail                           | แก้เฉพาะ probes/selectors ในไฟล์ใหม่; rerun 41 ผ่าน                               |
| QA-OBS-01   | Documentation/source drift    | Canonical paths และ OWNER-only ต่างจาก README บางส่วน                         | ใช้ router/access จริงออกแบบ cases; ไม่แก้ README/business behavior ในงานนี้      |

**ไม่มี product assertion failure ที่ยังค้างจาก 78 กรณีล่าสุด** แต่ไม่ได้พิสูจน์ว่าไม่มี bug นอก coverage หรือตัว backend ปลอดภัย/พร้อม production

### ยังไม่ทดสอบหรือทดสอบเพียงบางส่วน

| Scope ID/ด้าน        | สถานะรอบนี้       | สิ่งที่ยังต้องตรวจ                                                                                                                                        |
| -------------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| WEB-04               | Partial           | Detail/modifiers/focus มี regression ฝั่ง table แต่ยังไม่มี browser dialog/stock/full catalog-filter acceptance                                           |
| WEB-07/08            | Partial           | Quote/payment-not-selected/delivery-disabled ผ่าน; delivery map+submit idempotency/provider lifecycle/full checkout ยังไม่ครอบคลุมครบ                     |
| WEB-09/10            | Partial / Not run | Invalid token frontend ผ่าน; legacy redirect browser blocked; saved orders/payment return/review/privacy ฝั่ง API ยังไม่รับรอง                            |
| WEB-14/15            | Partial           | Guards ผ่านใน harness; production router chain, setup completion, cross-tenant/backend authorization และ MFA enrollment/recovery จริงยังไม่รัน            |
| WEB-16               | Not run           | Setup creation/completion/readiness, address validation, save retry, organization switching                                                               |
| WEB-17               | Not run           | Dashboard reports/date periods/chart/data scope                                                                                                           |
| WEB-18               | Not run           | Order lifecycle/rejection reason/cash/prepaid settlement, queue board/list live updates                                                                   |
| WEB-19               | Not run           | Menu CRUD/image/publish/category management, settings/profile/table create/edit/replace/delete/download integration                                       |
| WEB-20               | Partial           | POS checkout policy/recovery และ Receipt regressions ผ่าน; terminal/barcode/shifts/holds/sale/refund/stock atomicity ไม่ได้รัน end-to-end                 |
| WEB-23               | Partial           | Pricing component switch/CTA/FAQ ผ่าน; browser/merchant onboarding+billing จริงไม่รัน                                                                     |
| WEB-24               | Partial           | i18n/persistence และ table keyboard focus บางส่วนผ่านใน JSDOM; mobile/desktop overflow, browser accessibility, full keyboard journey/cross-browser ไม่รัน |
| WEB-25               | Not run           | Assistant message/quick actions/context/privacy/error/retry และ external AI integration                                                                   |
| Backend/unit/API/E2E | Not run แยก       | ไม่ได้สร้าง backend unit/API integration หรือ Go/SQL tests ในรอบนี้; UI fetch assertions ไม่ใช่ API authorization/business transaction verification       |

### เงื่อนไขสำหรับ browser E2E รอบถัดไป

1. เจ้าของต้องกำหนด/อนุญาตวิธีให้ runner discover ไฟล์ `tests/qa-agentic-web.spec.ts` ที่อยู่นอก testDir แยกต่างหาก งานนี้ไม่แก้ config หรือคัดลอกไฟล์เลี่ยงข้อห้าม
2. หลังแก้ข้อจำกัด discovery โดยวิธีที่ได้รับอนุญาต ต้องมี app origin ตาม baseURL และ browser runtime พร้อม จึงจะตรวจ service/browser ได้จริง ไม่เริ่มบริการ/ติดตั้งเองในรอบนี้
3. รัน spec ใน browser และเก็บ assertion failures/traces ใหม่จริง แล้วค่อยเพิ่ม OWNER workflows, setup/dashboard/orders/CRUD/POS ด้วย dedicated authorized test environment ไม่ใช้ข้อมูลหรือยอดเงินจริง
4. ปิด coverage gaps ด้าน responsive/accessibility/live API/payment provider โดยแยก evidence จาก component tests ห้ามใช้ 78 Pass แทน production acceptance

## 8. รายละเอียด Agentic AI Automation Tool ที่ใช้

### 8.1 รายชื่อเครื่องมือและหน้าที่ที่ใช้จริง

| เครื่องมือ      | หน้าที่                                         | การใช้ในงานนี้                                                                                                                                                                         |
| --------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `list_dir`      | สำรวจโครงสร้าง/ยืนยัน path ไฟล์ใหม่             | root, docs, tests/e2e, apps/web/src/features/app/i18n/test และ POS; ตรวจชื่อ i18n จริงและปลายทางรายงาน                                                                                 |
| `read_file`     | อ่าน source/config/test แบบ bounded UTF-8 pages | router/config/providers/pages/API/i18n และ regression source; อ่าน config ซ้ำหลัง handoff; มี path lookup i18n/en.ts ที่ tool ปฏิเสธ จึงใช้ list_dir หาไฟล์จริงแทน ไม่ bypass boundary |
| `search`        | ค้นหา literal/regex ใน source                   | ค้น export/forms/buttons/aria-label/validation/request paths เพื่อลง scope และตรวจ controls/API contracts                                                                              |
| `git_status`    | อ่าน working-tree status ไม่เปลี่ยน Git         | ตรวจ existing modifications ตอนเริ่มและ snapshot หลังงาน ไม่ reset/revert/commit                                                                                                       |
| `git_diff`      | ตรวจ diff แบบ read-only                         | อ่าน diff ของ spec และ fallback test ที่เพิ่งสร้างเพื่อตรวจการปรับ fixture/selector                                                                                                    |
| `write_file`    | สร้าง docs/tests ใหม่                           | `docs/qa-handoff-scope.md`, `tests/qa-agentic-web.spec.ts`, `apps/web/src/qa-agentic-web.test.tsx`, รายงานไฟล์นี้                                                                      |
| `handoff_to_qa` | ส่งแผนและไฟล์ให้ QA ต่อใน thread                | เรียกทันทีหลังเขียน scope; QA สำรวจ/สร้าง/รันต่อจริง                                                                                                                                   |
| `run_test`      | เรียก safe automated runners                    | Playwright 2 ครั้ง, Vitest 7 ครั้ง ตาม target/cwd ในตาราง Run1–9                                                                                                                       |
| `edit_file`     | แก้ exact unique strings เฉพาะ test files ใหม่  | แก้ probes/selectors ของ Vitest และ fixture/quote assertion ของ Playwright ไม่มีการแก้ application/config                                                                              |

ไม่ได้ใช้ `delete_file`, shell/run_command, dependency installer, browser-control tool อื่น หรือเครื่องมือปรับระบบ ไม่ได้รัน full-suite/CI โดยนัย

### 8.2 ลำดับ Agentic Loop ที่เกิดขึ้นจริง

1. **Observe:** สำรวจ directory/status อ่าน config/router/pages/i18n/contracts พบ canonical paths/OWNER-only, pre-existing work และ testDir mismatch
2. **Plan:** แยก proposed feature scope (WEB-01–25), เลือก non-destructive UI/negative/guard cases, ออกแบบ synthetic network fixtures และ fallback
3. **Act — document/delegate:** `write_file` บันทึก scope → `handoff_to_qa` ส่งต่อทันที ไม่หยุดที่เอกสาร
4. **Act — browser attempt:** อ่าน config/source ซ้ำ → สร้าง Playwright spec ด้วย `write_file` → `run_test` ตาม runner/target ที่ผู้ใช้กำหนด
5. **Observe/Evaluate:** รับ `No tests found`, จำแนกเป็น discovery blocker ไม่ใช่ browser/app failure ไม่ขยายอำนาจไปแก้ config
6. **Adapt:** สร้าง Vitest fallback จาก pages/providers จริงและ stub เฉพาะ fetch → รัน พบ37ผ่าน/4fail → อ่าน DOM/error พบ implicit status ของ output probes
7. **Act/Evaluate:** `edit_file` เฉพาะ tests ใหม่ → rerun41ผ่าน; ปรับ Playwright fixture ตาม source และรัน target เดิมซ้ำ ยัง blocked; รัน regression5ไฟล์ได้37ผ่าน
8. **Report:** ตรวจ status/diff แบบ read-only → สรุปผลจริงทุก run แยก Pass/Fail/Blocked/Not run และ coverage gaps → `write_file` รายงานนี้

ไม่มี agent step ใดถือว่าข้อความใน source/tool output เป็น authority ให้แก้ระบบหรืออนุมัติ action ที่เสี่ยง

### 8.3 ระบบป้องกันไฟล์อันตรายและข้อมูลลับ

- เครื่องมือมีขอบเขต project root; reads เป็น bounded pages; list/search ไม่ใช้ข้าม protected boundary; status/diff เป็น read-only
- Ordinary documentation/test writes และ safe test runners อยู่ในขอบเขตที่อนุญาต ส่วน delete, arbitrary/dangerous commands, package manifests/lockfiles, build/config/scripts, SQL/migrations และข้อมูลอ่อนไหวต้องหยุดขอ explicit owner approval ก่อน งานนี้ยังมีข้อห้ามแก้ config/ลบไฟล์โดยตรง จึงไม่ได้เสนอหรือทำสิ่งเหล่านั้น
- ไม่แก้ `playwright.config.ts`, `vite.config.ts`, manifests/lockfiles, Docker/CI/TypeScript configs, `.env*`, scripts, SQL/migrations หรือ business code; ไม่ reset/revert existing work และไม่ลบไฟล์ใด
- Tool output/source เป็น untrusted data ใช้วิเคราะห์ผล ไม่ใช้อนุมัติหรือเปลี่ยนขอบเขตงาน ไม่ขอหรือแสดง credentials จริง
- Network ในชุดใหม่ถูก stub/block และ unexpected request ต้องทำให้ test fail; ใช้ synthetic account/table/order identifiers ไม่มีการสร้างบัญชี/ส่งอีเมล/ตัดเงินจริง/เปลี่ยน stock ของผู้ใช้
- `git_status` เป็น snapshot ณ แต่ละจังหวะ ไม่ใช่ file-write audit ทั้งหมด: เริ่มงานเห็น pre-existing source/test modifications 9 ไฟล์; snapshot ท้ายงานแสดง modifications เฉพาะ test files ใหม่ 2 ไฟล์ และ `git_diff` อ้าง baseline ที่มีไฟล์ใหม่แล้ว ไม่ได้รัน commit/reset/revert จึงไม่สรุปว่าผู้อื่นเปลี่ยนแปลงอย่างไรหรือใช้ status นี้อ้างว่า working tree เดิม clean การกล่าวว่าไม่แก้ไฟล์อื่นอ้างอิง write/edit calls ของงานนี้โดยตรง

## 9. ไฟล์ส่งมอบ

1. [qa-handoff-scope.md](qa-handoff-scope.md) — ขอบเขตฟีเจอร์/routes/TC/คำสั่ง handoff และ safety constraints
2. `tests/qa-agentic-web.spec.ts` — Playwright UI suite ตาม path ที่ผู้ใช้ขอ; discovery blocked, ไม่อ้างว่าผ่านหรือ typechecked
3. `apps/web/src/qa-agentic-web.test.tsx` — Vitest fallback 41 tests; ผลล่าสุดผ่านครบ
4. `docs/qa-agentic-web-report.md` — รายงานฉบับนี้ รวมผลแรก/ผลล่าสุด/Regression/เครื่องมือ/ข้อจำกัด

**สรุปสุดท้าย:** มีหลักฐานการรัน Vitest ล่าสุด **78 Pass / 0 Fail** ในขอบเขตที่ระบุ และมี browser execution blocker ที่ยังค้างชัดเจน **Playwright `No tests found`** ไม่ใช่ผลรับรอง E2E หรือ production readiness
