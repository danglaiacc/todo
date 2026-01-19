# Task Manager CLI - Đặc tả Dự án Hoàn chỉnh

## 📚 Tổng quan

Ứng dụng quản lý công việc (Task Manager) chạy trên command-line với đầy đủ tính năng CRUD, tìm kiếm, lọc, thống kê, và xuất/nhập dữ liệu.

### Tính năng chính
- ✅ Tạo, đọc, cập nhật, xóa tasks
- 🎯 Mức độ ưu tiên (Priority levels)
- 🏷️ Hệ thống tags/categories
- 🔍 Tìm kiếm và lọc nâng cao
- 💾 Lưu trữ dữ liệu (JSON file)
- 🖥️ Giao diện CLI và Interactive mode
- 📊 Thống kê và báo cáo
- 📤 Xuất/Nhập dữ liệu (CSV, JSON, Markdown)
- ↩️ Hoàn tác/Làm lại (Undo/Redo)
- ⏰ Nhắc nhở và thông báo
- 📋 Task templates

---

## 🏗️ Kiến trúc Hệ thống

```
task-manager/
├── Models (Mô hình dữ liệu)
│   ├── Task
│   ├── Priority
│   └── Template
├── Core Logic (Logic nghiệp vụ)
│   ├── TaskManager
│   ├── Filter
│   ├── Statistics
│   └── History
├── Storage (Lưu trữ)
│   ├── FileIO
│   ├── Config
│   └── Export/Import
├── UI (Giao diện)
│   ├── CLI
│   ├── Display
│   └── Interactive
└── Tests (Kiểm thử)
```

---

## 📦 Module 1: Mô hình dữ liệu Task

### Mục tiêu
Định nghĩa cấu trúc dữ liệu để lưu trữ thông tin một task.

### 1.1 Task Structure

**Thuộc tính**:

| Tên | Kiểu dữ liệu | Bắt buộc | Mô tả | Giá trị mặc định |
|-----|--------------|----------|-------|------------------|
| `id` | unsigned integer | Có | ID duy nhất | Auto-increment |
| `title` | string | Có | Tiêu đề task | - |
| `description` | string | Không | Mô tả chi tiết | Empty string |
| `completed` | boolean | Có | Trạng thái hoàn thành | false |
| `created_at` | datetime | Có | Thời gian tạo | Thời điểm hiện tại |
| `priority` | enum Priority | Có | Mức độ ưu tiên | Medium |
| `tags` | array[string] | Có | Danh sách tags | Empty array |
| `due_date` | datetime nullable | Không | Hạn hoàn thành | null |

**Ràng buộc**:
- `id`: Số nguyên dương > 0, unique
- `title`: Không được rỗng, tối đa 200 ký tự
- `tags`: Mỗi tag tối đa 50 ký tự, không trùng lặp trong cùng task
- `due_date`: Phải >= created_at nếu có giá trị

### 1.2 Priority Enum

**Giá trị**:
```
Low      = 1
Medium   = 2
High     = 3
Urgent   = 4
```

**Chức năng**:
- Chuyển đổi từ string → enum (parse)
- Chuyển đổi từ enum → string (display)
- So sánh priority (để sắp xếp)

### 1.3 Methods của Task

**Constructor**:
```
new(id, title, description) -> Task
```
- Tạo task mới với thông tin cơ bản
- Tự động set: completed=false, created_at=now, priority=Medium, tags=[]

**Builder Methods** (method chaining):
```
with_priority(priority) -> Task
with_tags(tags[]) -> Task
with_due_date(datetime) -> Task
```
- Cho phép cấu hình task khi tạo
- Ví dụ: `Task.new(...).with_priority(High).with_tags(["urgent"])`

**Tag Management**:
```
add_tag(tag: string) -> void
remove_tag(tag: string) -> void
has_tag(tag: string) -> boolean
```

**Utility Methods**:
```
is_overdue() -> boolean
```
- Trả về true nếu: có due_date VÀ chưa completed VÀ due_date < now

---

## 📦 Module 2: TaskManager - Quản lý Collection

### Mục tiêu
Quản lý tập hợp nhiều tasks, cung cấp API CRUD.

### 2.1 TaskManager Structure

**Thuộc tính**:

| Tên | Kiểu | Mô tả |
|-----|------|-------|
| `tasks` | Map<id, Task> | Lưu trữ tasks theo ID |
| `next_id` | unsigned integer | ID tiếp theo sẽ dùng |
| `data_file` | string/path | Đường dẫn file lưu data |

### 2.2 CRUD Operations

**Create**:
```
add_task(title, description) -> Result<id, Error>
add_task_with_priority(title, description, priority) -> Result<id, Error>
```
- Validate: title không rỗng
- Tạo task mới với id = next_id
- Tăng next_id
- Trả về id của task mới tạo
- Error: EmptyTitle

**Read**:
```
get_task(id) -> Option<Task>
get_all_tasks() -> Array<Task>
task_count() -> integer
```
- `get_task`: Trả về task nếu tồn tại, null nếu không
- `get_all_tasks`: Trả về mảng tất cả tasks
- `task_count`: Đếm số lượng tasks

**Update**:
```
update_task(id, title?, description?) -> Result<void, Error>
set_priority(id, priority) -> Result<void, Error>
toggle_complete(id) -> Result<void, Error>
add_tag(id, tag) -> Result<void, Error>
remove_tag(id, tag) -> Result<void, Error>
set_due_date(id, datetime) -> Result<void, Error>
```
- Validate: id phải tồn tại
- title nếu cung cấp thì không được rỗng
- Error: TaskNotFound, EmptyTitle

**Delete**:
```
delete_task(id) -> Result<Task, Error>
```
- Xóa task khỏi collection
- Trả về task đã xóa (để có thể undo)
- Error: TaskNotFound

### 2.3 Advanced Operations

**Filter & Search**:
```
filter_tasks(filter: Filter) -> Array<Task>
search_tasks(query: string) -> Array<Task>
get_overdue_tasks() -> Array<Task>
```

**Sorting**:
```
get_sorted_tasks(sort_by: SortBy, order: SortOrder) -> Array<Task>
```
- `SortBy`: Id | Title | Priority | CreatedAt | DueDate
- `SortOrder`: Ascending | Descending

**Statistics**:
```
get_statistics() -> Statistics
```

---

## 📦 Module 3: Lưu trữ File (File I/O)

### Mục tiêu
Lưu và đọc dữ liệu tasks từ file JSON.

### 3.1 File Format

**File mặc định**: `tasks.json`

**Cấu trúc JSON**:
```json
[
  {
    "id": 1,
    "title": "Task title",
    "description": "Description",
    "completed": false,
    "created_at": "2024-01-15T10:30:00Z",
    "priority": "High",
    "tags": ["work", "urgent"],
    "due_date": "2024-01-20T17:00:00Z"
  }
]
```

### 3.2 Operations

**Save**:
```
save_to_file() -> Result<void, Error>
```
- Convert tasks map thành array
- Serialize thành JSON (format đẹp với indent)
- Ghi vào file
- Error: IoError, SerializationError

**Load**:
```
load_from_file() -> Result<TaskManager, Error>
load_from_path(path) -> Result<TaskManager, Error>
```
- Đọc file JSON
- Deserialize thành array tasks
- Tạo TaskManager mới
- Rebuild map từ array
- Tính next_id = max(task.id) + 1
- Error: IoError, DeserializationError, DataCorruption

**Auto-save Wrappers**:
```
add_task_and_save(...) -> Result<id, Error>
update_task_and_save(...) -> Result<void, Error>
delete_task_and_save(...) -> Result<Task, Error>
toggle_complete_and_save(...) -> Result<void, Error>
```
- Thực hiện operation
- Tự động save vào file
- Error: Kết hợp errors từ operation + save

### 3.3 Error Handling

**Error Cases**:
- File không tồn tại → Tạo TaskManager rỗng
- File rỗng → Tạo TaskManager rỗng
- JSON không hợp lệ → Error: DataCorruption
- Không có quyền ghi → Error: IoError
- Disk full → Error: IoError

---

## 📦 Module 4: CLI Interface

### Mục tiêu
Giao diện command-line cho phép người dùng tương tác với ứng dụng.

### 4.1 Command Structure

**Format chung**:
```
task-manager <COMMAND> [OPTIONS] [ARGS]
```

### 4.2 Commands

**1. Add - Thêm task mới**
```bash
task-manager add --title "Task title" [OPTIONS]

Options:
  -t, --title <TITLE>           Tiêu đề task (bắt buộc)
  -d, --description <DESC>      Mô tả chi tiết
  -p, --priority <PRIORITY>     Priority: low|medium|high|urgent
  -g, --tags <TAG>...           Tags (có thể nhiều)
  
Example:
  task-manager add -t "Fix bug" -d "Fix login error" -p high -g bug -g urgent
```

**2. List - Hiển thị danh sách**
```bash
task-manager list [OPTIONS]

Options:
  -p, --pending                 Chỉ hiện tasks chưa hoàn thành
  -c, --completed               Chỉ hiện tasks đã hoàn thành
  -s, --sort <FIELD>            Sắp xếp: id|title|priority|created|due
  --priority <PRIORITY>         Lọc theo priority
  -g, --tag <TAG>               Lọc theo tag
  
Example:
  task-manager list --pending --sort priority
  task-manager list --tag work --priority high
```

**3. Complete - Đánh dấu hoàn thành**
```bash
task-manager complete <ID>

Example:
  task-manager complete 5
```

**4. Delete - Xóa task**
```bash
task-manager delete <ID>

Example:
  task-manager delete 3
```

**5. Update - Cập nhật task**
```bash
task-manager update <ID> [OPTIONS]

Options:
  -t, --title <TITLE>           Tiêu đề mới
  -d, --description <DESC>      Mô tả mới
  -p, --priority <PRIORITY>     Priority mới
  
Example:
  task-manager update 2 -t "New title" -p urgent
```

**6. Priority - Đặt priority**
```bash
task-manager priority <ID> <PRIORITY>

Example:
  task-manager priority 1 high
```

**7. Tag - Thêm tag**
```bash
task-manager tag <ID> <TAG>

Example:
  task-manager tag 1 important
```

**8. Search - Tìm kiếm**
```bash
task-manager search <QUERY>

Example:
  task-manager search "bug fix"
```

**9. Overdue - Hiển thị tasks quá hạn**
```bash
task-manager overdue
```

**10. Stats - Thống kê**
```bash
task-manager stats
```

### 4.3 Interactive Mode

**Kích hoạt**: Chạy lệnh không có arguments
```bash
task-manager
```

**Menu**:
```
╔════════════════════════════════════════╗
║        TASK MANAGER - MENU             ║
╚════════════════════════════════════════╝

  1. Thêm task mới
  2. Sửa task
  3. Xóa task
  4. Thoát (và lưu)

Chọn chức năng (1-4): _
```

**Flows**:

1. **Thêm task**:
   - Nhập tiêu đề (bắt buộc)
   - Nhập mô tả (optional)
   - Hiển thị task vừa tạo

2. **Sửa task**:
   - Hiển thị danh sách tasks
   - Chọn ID
   - Sub-menu: 1) Đổi tiêu đề, 2) Đổi mô tả, 3) Toggle complete, 4) Cập nhật cả hai
   - Hiển thị task sau khi sửa

3. **Xóa task**:
   - Hiển thị danh sách tasks
   - Chọn ID
   - Xác nhận (y/n)
   - Hiển thị kết quả

4. **Thoát**:
   - Lưu tất cả thay đổi vào file
   - Hiển thị thông báo "Đã lưu"
   - Exit

### 4.4 Display Format

**Task Display**:
```
[Status] [Priority] [ID] Title [Overdue Warning]
   📝 Description
   🏷️ Tags
   📅 Due: YYYY-MM-DD HH:MM
   🕐 Created: YYYY-MM-DD HH:MM
```

**Status Icons**:
- ✅ = Completed
- ⬜ = Pending

**Priority Icons**:
- 🔴 = Urgent
- 🟠 = High
- 🟡 = Medium
- 🟢 = Low

**Example**:
```
⬜ 🔴 [1] Fix critical bug ⚠️ OVERDUE
   📝 Server crashes when processing large files
   🏷️ bug, urgent, backend
   📅 Due: 2024-01-15 17:00
   🕐 Created: 2024-01-10 09:30
```

---

## 📦 Module 5: Error Handling

### Mục tiêu
Xử lý lỗi một cách nhất quán và thân thiện với người dùng.

### 5.1 Error Types

**Custom Error Enum**:

```
TaskNotFound(id)
  Message: "Task với ID {id} không tồn tại"
  
EmptyTitle
  Message: "Tiêu đề không được để trống"
  
InvalidId(input)
  Message: "ID không hợp lệ: {input}"
  
IoError(error)
  Message: "Lỗi file I/O: {error}"
  
JsonError(error)
  Message: "Lỗi JSON: {error}"
  
DataCorruption(details)
  Message: "File dữ liệu bị lỗi: {details}"
```

### 5.2 Error Handling Strategy

**Return Types**:
- Operations thành công: `Result<T, Error>`
- Optional values: `Option<T>`

**Error Propagation**:
- Trong library code: Propagate errors lên caller
- Trong UI code: Catch và hiển thị thông báo thân thiện

**User-Facing Messages**:
```
✅ Success: "Đã thêm task với ID: 5"
❌ Error: "Lỗi: Task với ID 99 không tồn tại"
ℹ️ Info: "Chưa có task nào"
```

---

## 📦 Module 6: Filter & Search

### Mục tiêu
Cung cấp khả năng lọc và tìm kiếm tasks theo nhiều tiêu chí.

### 6.1 Filter Structure

**Filter Object**:

| Property | Type | Mô tả |
|----------|------|-------|
| `completed` | boolean? | Lọc theo trạng thái hoàn thành |
| `priority` | Priority? | Lọc theo priority |
| `tags` | array[string] | Lọc theo tags (phải có tất cả) |
| `search_text` | string? | Tìm trong title/description |
| `overdue_only` | boolean | Chỉ tasks quá hạn |
| `due_before` | datetime? | Tasks có due_date trước ngày này |

### 6.2 Filter Builder

**Methods**:
```
new() -> Filter
completed(boolean) -> Filter
priority(Priority) -> Filter
with_tag(string) -> Filter
search(string) -> Filter
overdue_only() -> Filter
due_before(datetime) -> Filter
```

**Usage Example**:
```
filter = Filter.new()
           .completed(false)
           .priority(High)
           .with_tag("urgent")
           .search("bug")
```

### 6.3 Filter Logic

**Match Algorithm**:
```
function matches(task, filter) -> boolean:
  if filter.completed is set:
    if task.completed != filter.completed:
      return false
      
  if filter.priority is set:
    if task.priority != filter.priority:
      return false
      
  for each tag in filter.tags:
    if not task.has_tag(tag):
      return false
      
  if filter.search_text is set:
    search_lower = filter.search_text.lowercase()
    if search_lower not in task.title.lowercase() AND
       search_lower not in task.description.lowercase():
      return false
      
  if filter.overdue_only:
    if not task.is_overdue():
      return false
      
  if filter.due_before is set:
    if task.due_date is null OR task.due_date > filter.due_before:
      return false
      
  return true
```

### 6.4 Sort Functionality

**Sort Fields**:
- `Id`: Theo ID
- `Title`: Theo tiêu đề (alphabetical)
- `Priority`: Theo priority (Urgent → Low)
- `CreatedAt`: Theo thời gian tạo
- `DueDate`: Theo hạn hoàn thành (tasks có due_date trước, null cuối)

**Sort Order**:
- `Ascending`: Tăng dần
- `Descending`: Giảm dần

**Function**:
```
sort_tasks(tasks[], sort_by, order) -> void
```
- Sắp xếp in-place
- Priority: Số càng cao càng ưu tiên (Urgent=4, Low=1)
- DueDate: Tasks có due_date sort trước tasks null

---

## 📦 Module 7: Statistics

### Mục tiêu
Tính toán và hiển thị thống kê về tasks.

### 7.1 Statistics Structure

**Properties**:

| Tên | Type | Mô tả |
|-----|------|-------|
| `total` | integer | Tổng số tasks |
| `completed` | integer | Số tasks đã hoàn thành |
| `pending` | integer | Số tasks chưa hoàn thành |
| `overdue` | integer | Số tasks quá hạn |
| `completion_rate` | float | Tỷ lệ hoàn thành (%) |
| `by_priority` | PriorityStats | Phân bổ theo priority |

**PriorityStats**:
```
{
  low: integer,
  medium: integer,
  high: integer,
  urgent: integer
}
```

### 7.2 Calculation

**Function**:
```
calculate_statistics(tasks[]) -> Statistics
```

**Logic**:
```
total = tasks.length
completed = count(tasks where completed = true)
pending = total - completed
overdue = count(tasks where is_overdue() = true)
completion_rate = (completed / total) * 100 if total > 0 else 0

low = count(tasks where priority = Low)
medium = count(tasks where priority = Medium)
high = count(tasks where priority = High)
urgent = count(tasks where priority = Urgent)
```

### 7.3 Display Format

```
📊 TASK STATISTICS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total tasks:      25
Completed:        15 (60.0%)
Pending:          10
Overdue:          3

By Priority:
  🔴 Urgent:      2
  🟠 High:        5
  🟡 Medium:      12
  🟢 Low:         6
```

---

## 📦 Module 8: Export/Import

### Mục tiêu
Xuất và nhập dữ liệu tasks ở nhiều định dạng.

### 8.1 Export Formats

**JSON Export**:
```
export_json(tasks[], filepath) -> Result<void, Error>
```
- Format: Same as tasks.json
- Pretty-printed with indentation

**CSV Export**:
```
export_csv(tasks[], filepath) -> Result<void, Error>
```
- Header: `ID,Title,Description,Completed,Priority,Tags,Created,DueDate`
- Tags: Separated by semicolon (`;`)
- Escape: Double quotes for fields with commas
- Example:
  ```csv
  1,"Fix bug","Server crash",false,High,"bug;urgent",2024-01-15T10:00:00Z,2024-01-20T17:00:00Z
  ```

**Markdown Export**:
```
export_markdown(tasks[], filepath) -> Result<void, Error>
```
- Format:
  ```markdown
  # Task List
  
  ## [x] Task Title
  
  **Priority:** High
  
  Task description here
  
  **Tags:** tag1, tag2
  
  **Created:** 2024-01-15 10:00
  
  **Due:** 2024-01-20 17:00
  
  ---
  ```
- `[x]` = completed, `[ ]` = pending

### 8.2 Import Formats

**JSON Import**:
```
import_json(filepath) -> Result<Task[], Error>
```
- Parse JSON file
- Validate structure
- Return array of tasks
- Error: InvalidFormat, IoError

**CSV Import**:
```
import_csv(filepath) -> Result<Task[], Error>
```
- Parse CSV with header
- Convert each row to Task
- Handle escaped fields
- Tags: Split by semicolon
- Error: InvalidFormat, ParseError

### 8.3 Validation Rules

**On Import**:
- ID phải unique
- Title không được rỗng
- Priority phải valid (low|medium|high|urgent)
- Dates phải valid ISO 8601 format
- Tags không được chứa dấu phẩy

---

## 📦 Module 9: Configuration

### Mục tiêu
Quản lý cấu hình ứng dụng.

### 9.1 Config Structure

**Format**: TOML file (`config.toml`)

```toml
[general]
auto_save = true
show_ids = true
date_format = "%Y-%m-%d %H:%M"

[display]
theme = "default"  # default | minimal | colorful
show_icons = true
compact_mode = false

[defaults]
priority = "medium"
tags = []
```

### 9.2 Config Object

**Properties**:

| Section | Property | Type | Default | Mô tả |
|---------|----------|------|---------|-------|
| general | auto_save | boolean | true | Tự động lưu sau mỗi thao tác |
| general | show_ids | boolean | true | Hiển thị ID trong list |
| general | date_format | string | "%Y-%m-%d %H:%M" | Format hiển thị ngày |
| display | theme | string | "default" | Theme màu sắc |
| display | show_icons | boolean | true | Hiển thị emoji icons |
| display | compact_mode | boolean | false | Chế độ hiển thị gọn |
| defaults | priority | string | "medium" | Priority mặc định cho task mới |
| defaults | tags | array | [] | Tags mặc định |

### 9.3 Operations

```
load_config() -> Result<Config, Error>
save_config(config) -> Result<void, Error>
get_default() -> Config
```

**Behavior**:
- Nếu file không tồn tại: Tạo file với config mặc định
- Nếu file corrupt: Trả về error, không overwrite
- Auto-create config khi first run

---

## 📦 Module 10: Undo/Redo System

### Mục tiêu
Cho phép hoàn tác và làm lại các thao tác.

### 10.1 Action Types

**Action Enum**:
```
Add { task: Task }
Delete { task: Task }
Update { 
  id: integer,
  old_task: Task,
  new_task: Task
}
ToggleComplete {
  id: integer,
  old_state: boolean
}
```

### 10.2 History Structure

**Properties**:
- `undo_stack`: Stack of Actions (max size: 50)
- `redo_stack`: Stack of Actions

### 10.3 Operations

```
push(action) -> void
  - Add action to undo_stack
  - Clear redo_stack
  - If stack full, remove oldest

undo() -> Option<Action>
  - Pop from undo_stack
  - Push to redo_stack
  - Return action to reverse
  
redo() -> Option<Action>
  - Pop from redo_stack
  - Push to undo_stack
  - Return action to replay

can_undo() -> boolean
can_redo() -> boolean
clear() -> void
```

### 10.4 Integration

**Recording Actions**:
- After `add_task`: Push Add action
- After `delete_task`: Push Delete action (với task đã xóa)
- After `update_task`: Push Update action (với old và new state)
- After `toggle_complete`: Push ToggleComplete

**Executing Undo**:
```
action = history.undo()
match action:
  Add { task }:
    taskManager.delete_task(task.id)
  Delete { task }:
    taskManager.add_task_direct(task)  # Restore exact task
  Update { id, old_task, new_task }:
    taskManager.replace_task(id, old_task)
  ToggleComplete { id, old_state }:
    taskManager.set_completed(id, old_state)
```

**Executing Redo**: Inverse of undo

---

## 📦 Module 11: Reminders & Notifications

### Mục tiêu
Thông báo tasks sắp đến hạn và quá hạn.

### 11.1 Reminder Types

```
Overdue
  - Task đã quá hạn (due_date < now, not completed)
  
DueSoon
  - Task sẽ đến hạn trong 24h
  
Upcoming
  - Task sẽ đến hạn trong 7 ngày
```

### 11.2 Check Algorithm

```
function check_reminders(tasks[]) -> Reminder[]:
  reminders = []
  now = current_datetime()
  
  for task in tasks:
    if task.completed:
      continue
      
    if task.due_date is null:
      continue
      
    time_left = task.due_date - now
    
    if time_left < 0:
      reminders.add(Reminder {
        task_id: task.id,
        title: task.title,
        kind: Overdue,
        time_left: time_left
      })
    else if time_left < 24 hours:
      reminders.add(Reminder {
        kind: DueSoon,
        ...
      })
    else if time_left < 7 days:
      reminders.add(Reminder {
        kind: Upcoming,
        ...
      })
      
  return reminders
```

### 11.3 Display

**At Startup**:
```
🔔 REMINDERS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️  OVERDUE: Fix bug (ID: 3)
🔴 Due in 5 hours: Meeting prep (ID: 7)
🟡 Due in 3 days: Report (ID: 12)
```

---

## 📦 Module 12: Task Templates

### Mục tiêu
Tạo templates cho các loại tasks thường dùng.

### 12.1 Template Structure

```
{
  name: string,           # Unique identifier
  title: string,          # Template title
  description: string,    # Template description
  priority: Priority,
  tags: string[]
}
```

### 12.2 Default Templates

**Bug Fix**:
```
name: "bugfix"
title: "Fix: "
description: "Bug description and steps to reproduce"
priority: High
tags: ["bug", "fix"]
```

**Feature**:
```
name: "feature"
title: "Feature: "
description: "Feature requirements and acceptance criteria"
priority: Medium
tags: ["feature", "enhancement"]
```

**Meeting**:
```
name: "meeting"
title: "Meeting: "
description: "Agenda:\n1.\n2.\n3."
priority: Medium
tags: ["meeting"]
```

### 12.3 Operations

```
create_from_template(template_name) -> Result<Task, Error>
list_templates() -> Template[]
add_template(template) -> Result<void, Error>
delete_template(name) -> Result<void, Error>
```

**Storage**: `templates.json` file

---

## 🧪 Module 13: Testing

### Mục tiêu
Đảm bảo chất lượng code thông qua unit tests và integration tests.

### 13.1 Unit Tests

**Task Tests**:
- `test_new_task_has_default_values`
- `test_builder_pattern`
- `test_add_tag`
- `test_remove_tag`
- `test_has_tag`
- `test_is_overdue`

**TaskManager Tests**:
- `test_new_manager_is_empty`
- `test_add_task_increments_id`
- `test_add_empty_title_fails`
- `test_get_task`
- `test_get_nonexistent_task_returns_null`
- `test_update_task`
- `test_delete_task`
- `test_toggle_complete`
- `test_operations_on_nonexistent_task_fail`

**Filter Tests**:
- `test_filter_by_completed`
- `test_filter_by_priority`
- `test_filter_by_tag`
- `test_search_in_title`
- `test_search_in_description`
- `test_multiple_filters`

**Statistics Tests**:
- `test_calculate_with_empty_tasks`
- `test_completion_rate`
- `test_priority_distribution`

### 13.2 Integration Tests

**File I/O Tests**:
- `test_save_and_load`
  - Tạo tasks → Save → Load → Verify data giống nhau
  
- `test_load_nonexistent_file`
  - Load file không tồn tại → Trả về manager rỗng
  
- `test_load_corrupted_file`
  - Load file JSON không hợp lệ → Error
  
- `test_empty_file_handling`
  - Load file rỗng → Manager rỗng

**Workflow Tests**:
- `test_complete_workflow`
  - Add tasks → Update → Complete → Delete → Verify state

**Concurrent Tests**:
- `test_multiple_managers_different_files`
  - Tạo 2 managers với 2 files khác nhau → Verify độc lập

### 13.3 Test Utilities

**Helpers**:
- `create_test_task(id, title) -> Task`
- `create_test_manager() -> TaskManager`
- `assert_task_equals(task1, task2)`

**Temporary Files**:
- Mỗi test dùng temporary directory riêng
- Auto-cleanup sau test

---

## 📋 Implementation Checklist

### Phase 1: Core (Essential)
- [ ] Module 1: Task data structure
- [ ] Module 2: TaskManager CRUD
- [ ] Module 3: File I/O (JSON)
- [ ] Module 4: Basic CLI (add, list, delete, complete)
- [ ] Module 5: Error handling

### Phase 2: Enhanced Features
- [ ] Module 6: Filter & Search
- [ ] Module 6: Priority system
- [ ] Module 6: Tags system
- [ ] Module 7: Statistics
- [ ] Module 4: Interactive mode

### Phase 3: Advanced Features
- [ ] Module 8: Export/Import
- [ ] Module 9: Configuration
- [ ] Module 10: Undo/Redo
- [ ] Module 11: Reminders
- [ ] Module 12: Templates

### Phase 4: Testing & Polish
- [ ] Module 13: Unit tests
- [ ] Module 13: Integration tests
- [ ] Documentation
- [ ] Error messages refinement
- [ ] Performance optimization

---

## 🎯 Learning Objectives

Sau khi hoàn thành project này, bạn sẽ nắm vững:

### Data Structures
- Structs/Classes
- Enums
- Collections (Map, Array)
- Optional/Nullable types

### Programming Concepts
- CRUD operations
- Builder pattern
- Error handling (Result/Option types)
- File I/O
- JSON serialization/deserialization
- Command-line parsing
- Filtering & sorting algorithms
- Statistics calculation

### Software Engineering
- Module organization
- Separation of concerns
- Testing (unit + integration)
- Error recovery
- Data validation
- User input handling

### Specific Language Features
- Memory management (ownership/borrowing cho Rust, GC cho Go/Java, etc.)
- Error handling idioms
- Standard library usage
- Package management
- Testing frameworks

---

## 📚 Additional Resources

### Data Formats
- JSON: https://www.json.org/
- CSV: https://tools.ietf.org/html/rfc4180
- TOML: https://toml.io/
- Markdown: https://commonmark.org/

### Algorithms
- Filtering: Linear search with predicates
- Sorting: Comparison-based sorting
- Statistics: Aggregation operations

### CLI Design
- POSIX conventions
- Subcommands pattern
- Flag parsing

---

## 💡 Extension Ideas

Sau khi hoàn thành core features, bạn có thể mở rộng:

1. **Database Storage**: SQLite thay vì JSON
2. **Web API**: REST API server
3. **Web UI**: Browser-based interface
4. **Mobile App**: iOS/Android companion app
5. **Sync**: Multi-device synchronization
6. **Recurring Tasks**: Daily/weekly/monthly tasks
7. **Subtasks**: Hierarchical task structure
8. **Time Tracking**: Log time spent on tasks
9. **Pomodoro Timer**: Integrated time management
10. **Collaboration**: Multi-user support
11. **Attachments**: File attachments to tasks
12. **Dependencies**: Task dependencies (blocking)
13. **Projects**: Group tasks into projects
14. **Kanban Board**: Visual task board
15. **Calendar View**: Calendar integration

---

## 🔍 Testing Scenarios

### Manual Testing Checklist

**Basic Operations**:
- [ ] Add task with only title
- [ ] Add task with all fields
- [ ] List empty tasks
- [ ] List multiple tasks
- [ ] Complete a task
- [ ] Uncomplete a task
- [ ] Update task title
- [ ] Update task description
- [ ] Delete task
- [ ] Delete nonexistent task (should error)

**Advanced Operations**:
- [ ] Filter by completed status
- [ ] Filter by priority
- [ ] Filter by tag
- [ ] Search by keyword
- [ ] Sort by different fields
- [ ] View statistics
- [ ] Export to JSON
- [ ] Export to CSV
- [ ] Import from JSON
- [ ] Undo add operation
- [ ] Redo undo
- [ ] View reminders

**Edge Cases**:
- [ ] Empty title (should error)
- [ ] Very long title (200+ chars)
- [ ] Special characters in title
- [ ] Invalid priority value
- [ ] Invalid date format
- [ ] Corrupt JSON file
- [ ] Empty JSON file
- [ ] File permission errors
- [ ] Disk full scenario

**Interactive Mode**:
- [ ] Navigate menu
- [ ] Add task flow
- [ ] Edit task flow
- [ ] Delete task flow
- [ ] Exit and save

---

## 📊 Success Metrics

Project hoàn thành khi:

### Functionality
- ✅ Tất cả CRUD operations hoạt động
- ✅ Data được lưu và load chính xác
- ✅ CLI commands parse và execute đúng
- ✅ Interactive mode hoạt động mượt mà
- ✅ Search và filter trả về kết quả chính xác
- ✅ Export/Import không mất dữ liệu

### Code Quality
- ✅ Tất cả unit tests pass
- ✅ Tất cả integration tests pass
- ✅ Error handling comprehensive
- ✅ Code có documentation
- ✅ Không có code smell nghiêm trọng

### User Experience
- ✅ Error messages rõ ràng và hữu ích
- ✅ Output format dễ đọc
- ✅ Performance acceptable (< 1s cho most operations)
- ✅ Help text đầy đủ
- ✅ Examples trong help

