# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để người giao việc đọc diff và tự lưu thay đổi, chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in các thành viên đang trong nhóm chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Tạo `src/dues.js` chứa hàm `unpaidLines(entries, members, month)` tính số tiền đã nộp, so với `MONTHLY_DUES` và trả về mảng dòng cần in. `src/app.js` chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, gọi `unpaidLines`, in kết quả và đặt mã thoát. Không sửa `data/`.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`); dùng lại `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `entriesOfMonth`, `MONTHLY_DUES` có sẵn.
- Không sửa `data/`; không cài thêm gói npm; dừng sau mỗi task để người giao việc đọc diff.
- `npm test` phải qua hết sau mỗi task.

---

### Task 1: Tạo `src/dues.js` với hàm `unpaidLines`

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES` (`src/ledger.js`), `monthLabel` (`src/month.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Viết `unpaidLines(entries, members, month)` trong `src/dues.js`**

  Lọc các khoản của `month` bằng `entriesOfMonth(entries, month)` và chỉ lấy khoản có `amount > 0` (bỏ khoản chi âm). Nếu tháng chưa có khoản nộp nào, trả về `[\`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.\`]`. Ngược lại, duyệt `members` theo đúng thứ tự trong `data/members.json`, chỉ xét thành viên có `active === true`, cộng dồn `amount` theo `samePerson(entry.name, member.name)`. Nếu tổng nộp nhỏ hơn `MONTHLY_DUES`, thêm dòng `` `- ${member.name}: còn thiếu ${vnd(MONTHLY_DUES - paid)}` ``. Nếu không có ai thiếu, trả về `[\`Tháng ${monthLabel(month)}: mọi người đã nộp đủ.\`]`; nếu có, chèn dòng đầu `` `Tháng ${monthLabel(month)}: ${owing.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})` ``.

- [ ] **Step 2: Kiểm hàm `unpaidLines` và bộ test hiện có**

  Run: `node -e "const { unpaidLines } = require('./src/dues'); const { loadEntries, loadMembers } = require('./src/ledger'); console.log(unpaidLines(loadEntries(), loadMembers(), '2026-11').join('\n'));"`
  Expected:
  ```text
  Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
  - Nam: còn thiếu 100.000 đ
  - Hà: còn thiếu 50.000 đ
  ```
  mã thoát 0

  Run: `npm test`
  Expected: 6 test cũ qua hết (`pass 6`, `fail 0`), mã thoát 0

- [ ] **Step 3: Dừng để người giao việc đọc diff của `src/dues.js`**

---

### Task 2: Nối lệnh `unpaid` trong `src/app.js`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines(entries, members, month)` từ `src/dues.js` (Task 1), `loadEntries`, `loadMembers` từ `src/ledger.js`, `parseMonth` từ `src/month.js`.
- Produces: nhánh `command === 'unpaid'` trong `main(args)` của `src/app.js`.

- [ ] **Step 1: Sửa `src/app.js` để nối lệnh `unpaid`**

  Khi `command === 'unpaid'`: nếu `monthText === undefined`, in `Cách dùng: node src/app.js unpaid <YYYY-MM>` bằng `console.error` và trả về `1`; gọi `month = parseMonth(monthText)`, nếu `!month`, in `` `Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)` `` bằng `console.error` và trả về `1`; gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng bằng `console.log` và trả về `0`. Cập nhật dòng báo lệnh sai thành `Các lệnh: total, unpaid`.

- [ ] **Step 2: Kiểm lệnh `unpaid` cho tháng có người thiếu và hai trường hợp lỗi đầu vào**

  Run: `node src/app.js unpaid 2026-11`
  Expected:
  ```text
  Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
  - Nam: còn thiếu 100.000 đ
  - Hà: còn thiếu 50.000 đ
  ```
  mã thoát 0

  Run: `node src/app.js unpaid 2026-13`
  Expected: `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` ra stderr, mã thoát 1

  Run: `node src/app.js unpaid`
  Expected: `Cách dùng: node src/app.js unpaid <YYYY-MM>` ra stderr, mã thoát 1

- [ ] **Step 3: Dừng để người giao việc đọc diff của `src/app.js`**

---

### Task 3: Thêm test đơn vị cho `src/dues.js` và kiểm các nhánh còn lại

**Files:**
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `unpaidLines` từ `../src/dues` (Task 1), `loadEntries`, `loadMembers` từ `../src/ledger`.
- Produces: bộ test đơn vị trong `test/dues.test.js` cho tháng còn thiếu, tháng đã nộp đủ, tháng chưa có khoản nộp, bỏ qua thành viên `active: false`, cộng dồn nhiều lần nộp và bỏ qua khoản chi âm.

- [ ] **Step 1: Tạo `test/dues.test.js` dùng `node:test` và `node:assert/strict`**

  Viết các ca kiểm cho `unpaidLines` trên sổ thật và dữ liệu nhỏ trong bộ nhớ cho từng nhánh đã chốt trong spec.

- [ ] **Step 2: Kiểm các nhánh còn lại của lệnh `unpaid`, phần cũ và trạng thái thư mục `data/`**

  Run: `node src/app.js unpaid 2026-10`
  Expected: `Tháng 10/2026: mọi người đã nộp đủ.`, mã thoát 0

  Run: `node src/app.js unpaid 2026-12`
  Expected: `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`, mã thoát 0

  Run: `node src/app.js total 2026-11`
  Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`, mã thoát 0

  Run: `npm test`
  Expected: 6 test cũ và các test mới trong `test/dues.test.js` qua hết (`fail 0`), mã thoát 0

  Run: `git status --short data/`
  Expected: không in dòng nào, mã thoát 0

- [ ] **Step 3: Dừng để người giao việc đọc diff của `test/dues.test.js`**
