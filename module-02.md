# Module 2: TaskManager - Quản lý Collection

## Mục tiêu
Học cách quản lý tập hợp nhiều tasks với các thao tác CRUD (Create, Read, Update, Delete).

## Điều kiện tiên quyết
- Hoàn thành Module 1 (có file `src/task.rs`)

## Kiến thức Rust cần nắm

### 2.1 HashMap
**HashMap** là cấu trúc dữ liệu key-value, cho phép truy cập nhanh O(1).

```rust
use std::collections::HashMap;

// Tạo HashMap mới
let mut map: HashMap<u32, String> = HashMap::new();

// Thêm phần tử
map.insert(1, String::from("Hello"));

// Lấy phần tử (trả về Option)
let value = map.get(&1);  // Some(&"Hello")

// Xóa phần tử (trả về Option chứa giá trị đã xóa)
let removed = map.remove(&1);  // Some("Hello")
```

**So sánh với Vec:**
| | HashMap | Vec |
|---|---------|-----|
| Truy cập | O(1) bằng key | O(1) bằng index |
| Tìm kiếm | O(1) | O(n) |
| Thứ tự | Không đảm bảo | Đảm bảo |
| Sử dụng | Khi cần lookup nhanh | Khi cần thứ tự |

### 2.2 Result<T, E>
**Result** là cách Rust xử lý lỗi, tốt hơn exception.

```rust
enum Result<T, E> {
    Ok(T),   // Thành công, chứa giá trị T
    Err(E),  // Thất bại, chứa lỗi E
}
```

**Cách sử dụng:**
```rust
fn divide(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        Err(String::from("Không thể chia cho 0"))
    } else {
        Ok(a / b)
    }
}

// Xử lý Result
match divide(10, 2) {
    Ok(result) => println!("Kết quả: {}", result),
    Err(e) => println!("Lỗi: {}", e),
}
```

### 2.3 Mutable Reference (&mut)
Rust cho phép có **một** mutable reference hoặc **nhiều** immutable references.

```rust
let mut data = vec![1, 2, 3];

// Mutable borrow - có thể thay đổi
let ref_mut = &mut data;
ref_mut.push(4);

// Immutable borrow - chỉ đọc
let ref1 = &data;
let ref2 = &data;  // OK, nhiều immutable
```

### 2.4 Option Methods
```rust
let opt: Option<i32> = Some(5);

// Các method hữu ích
opt.is_some();           // true
opt.is_none();           // false
opt.unwrap();            // 5 (panic nếu None)
opt.unwrap_or(0);        // 5 (trả về 0 nếu None)
opt.map(|x| x * 2);      // Some(10)

// ok_or: chuyển Option thành Result
opt.ok_or("Error msg");  // Ok(5) hoặc Err("Error msg")
```

### 2.5 get_mut vs get
```rust
let mut map: HashMap<u32, String> = HashMap::new();
map.insert(1, "Hello".into());

// get: trả về immutable reference
let value = map.get(&1);  // Option<&String>

// get_mut: trả về mutable reference
let value_mut = map.get_mut(&1);  // Option<&mut String>
if let Some(v) = value_mut {
    v.push_str(" World");  // Có thể thay đổi
}
```

---

## Thực hành từng bước

### Bước 1: Tạo file task_manager.rs

**Tạo file mới:** `src/task_manager.rs`

```rust
use std::collections::HashMap;
use crate::task::{Task, Priority};

/// Struct quản lý collection các tasks
pub struct TaskManager {
    /// Lưu trữ tasks theo ID để truy cập nhanh O(1)
    tasks: HashMap<u32, Task>,
    /// ID tiếp theo sẽ được gán cho task mới
    next_id: u32,
}
```

**Giải thích:**
- `use crate::task::{Task, Priority};`: Import từ module task trong cùng crate
- `tasks: HashMap<u32, Task>`: Key là ID (u32), value là Task
- `next_id`: Đảm bảo mỗi task có ID duy nhất

---

### Bước 2: Implement Constructor

**Tiếp tục trong file:** `src/task_manager.rs`

```rust
impl TaskManager {
    /// Tạo TaskManager mới, rỗng
    pub fn new() -> Self {
        TaskManager {
            tasks: HashMap::new(),
            next_id: 1,  // ID bắt đầu từ 1
        }
    }

    /// Trả về số lượng tasks
    pub fn task_count(&self) -> usize {
        self.tasks.len()
    }

    /// Kiểm tra có task nào không
    pub fn is_empty(&self) -> bool {
        self.tasks.is_empty()
    }
}
```

**Giải thích:**
- `usize`: Kiểu số nguyên phù hợp với kích thước collection trên platform hiện tại

---

### Bước 3: Implement Create Operation

**Tiếp tục trong file:** `src/task_manager.rs`

```rust
impl TaskManager {
    // ... (giữ nguyên code trước)

    /// Thêm task mới với title và description
    /// Trả về ID của task vừa tạo hoặc Error nếu title rỗng
    pub fn add_task(&mut self, title: String, description: String) -> Result<u32, String> {
        // Validate: title không được rỗng
        if title.trim().is_empty() {
            return Err(String::from("Tiêu đề không được để trống"));
        }

        let id = self.next_id;
        let task = Task::new(id, title, description);
        self.tasks.insert(id, task);
        self.next_id += 1;

        Ok(id)
    }

    /// Thêm task mới với priority
    pub fn add_task_with_priority(
        &mut self,
        title: String,
        description: String,
        priority: Priority,
    ) -> Result<u32, String> {
        if title.trim().is_empty() {
            return Err(String::from("Tiêu đề không được để trống"));
        }

        let id = self.next_id;
        let task = Task::new(id, title, description).with_priority(priority);
        self.tasks.insert(id, task);
        self.next_id += 1;

        Ok(id)
    }
}
```

**Giải thích:**
1. **`title.trim().is_empty()`:**
   - `trim()`: Loại bỏ whitespace đầu/cuối
   - `is_empty()`: Kiểm tra chuỗi rỗng

2. **Return type `Result<u32, String>`:**
   - `Ok(id)`: Thành công, trả về ID
   - `Err(String)`: Thất bại, trả về thông báo lỗi

3. **`&mut self`:** Cần mutable reference vì thay đổi HashMap và next_id

---

### Bước 4: Implement Read Operations

**Tiếp tục trong file:** `src/task_manager.rs`

```rust
impl TaskManager {
    // ... (giữ nguyên code trước)

    /// Lấy task theo ID
    /// Trả về None nếu không tìm thấy
    pub fn get_task(&self, id: u32) -> Option<&Task> {
        self.tasks.get(&id)
    }

    /// Lấy mutable reference đến task theo ID
    /// Dùng khi cần thay đổi task trực tiếp
    pub fn get_task_mut(&mut self, id: u32) -> Option<&mut Task> {
        self.tasks.get_mut(&id)
    }

    /// Lấy tất cả tasks dưới dạng Vec
    /// Trả về vector các references đến tasks
    pub fn get_all_tasks(&self) -> Vec<&Task> {
        self.tasks.values().collect()
    }

    /// Lấy tất cả tasks, sắp xếp theo ID
    pub fn get_all_tasks_sorted(&self) -> Vec<&Task> {
        let mut tasks: Vec<&Task> = self.tasks.values().collect();
        tasks.sort_by_key(|t| t.id);
        tasks
    }
}
```

**Giải thích:**

1. **`Option<&Task>`:** Trả về reference đến Task, không chuyển ownership
2. **`self.tasks.values()`:** Iterator qua tất cả values trong HashMap
3. **`.collect()`:** Chuyển iterator thành collection (Vec trong trường hợp này)
4. **`sort_by_key(|t| t.id)`:** Sắp xếp theo field id của task

---

### Bước 5: Implement Update Operations

**Tiếp tục trong file:** `src/task_manager.rs`

```rust
impl TaskManager {
    // ... (giữ nguyên code trước)

    /// Cập nhật title và/hoặc description của task
    pub fn update_task(
        &mut self,
        id: u32,
        title: Option<String>,
        description: Option<String>,
    ) -> Result<(), String> {
        // Lấy mutable reference đến task
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        // Cập nhật title nếu có
        if let Some(new_title) = title {
            if new_title.trim().is_empty() {
                return Err(String::from("Tiêu đề không được để trống"));
            }
            task.title = new_title;
        }

        // Cập nhật description nếu có
        if let Some(new_desc) = description {
            task.description = new_desc;
        }

        Ok(())
    }

    /// Đặt priority cho task
    pub fn set_priority(&mut self, id: u32, priority: Priority) -> Result<(), String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        task.priority = priority;
        Ok(())
    }

    /// Toggle trạng thái completed của task
    pub fn toggle_complete(&mut self, id: u32) -> Result<bool, String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        task.completed = !task.completed;
        Ok(task.completed)  // Trả về trạng thái mới
    }

    /// Đánh dấu task là completed
    pub fn complete_task(&mut self, id: u32) -> Result<(), String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        task.completed = true;
        Ok(())
    }

    /// Đánh dấu task là chưa completed
    pub fn uncomplete_task(&mut self, id: u32) -> Result<(), String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        task.completed = false;
        Ok(())
    }
}
```

**Giải thích chi tiết:**

1. **`.ok_or_else(|| ...)?`:**
   - `ok_or_else`: Chuyển `Option` thành `Result`
   - Nếu `None` → `Err` với message được tạo bởi closure
   - `?`: Propagate error lên nếu là `Err`, unwrap nếu là `Ok`

2. **`if let Some(x) = option`:**
   - Pattern matching đơn giản cho Option
   - Chỉ thực hiện block nếu có giá trị

3. **`format!("Task với ID {} không tồn tại", id)`:**
   - Macro tạo String với formatting

---

### Bước 6: Implement Tag Operations

**Tiếp tục trong file:** `src/task_manager.rs`

```rust
impl TaskManager {
    // ... (giữ nguyên code trước)

    /// Thêm tag vào task
    pub fn add_tag(&mut self, id: u32, tag: String) -> Result<(), String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        task.add_tag(tag);
        Ok(())
    }

    /// Xóa tag khỏi task
    pub fn remove_tag(&mut self, id: u32, tag: &str) -> Result<(), String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        task.remove_tag(tag);
        Ok(())
    }
}
```

---

### Bước 7: Implement Delete Operation

**Tiếp tục trong file:** `src/task_manager.rs`

```rust
impl TaskManager {
    // ... (giữ nguyên code trước)

    /// Xóa task theo ID
    /// Trả về task đã xóa (để có thể undo sau này)
    pub fn delete_task(&mut self, id: u32) -> Result<Task, String> {
        self.tasks.remove(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))
    }

    /// Xóa tất cả tasks đã completed
    /// Trả về số lượng tasks đã xóa
    pub fn clear_completed(&mut self) -> usize {
        let before = self.tasks.len();
        self.tasks.retain(|_, task| !task.completed);
        before - self.tasks.len()
    }
}
```

**Giải thích:**

1. **`self.tasks.remove(&id)`:** Xóa và trả về `Option<Task>`
2. **`retain(|_, task| !task.completed)`:**
   - Giữ lại phần tử thỏa điều kiện
   - `|_, task|`: Closure với 2 params (key và value), `_` bỏ qua key

---

### Bước 8: Implement Query Operations

**Tiếp tục trong file:** `src/task_manager.rs`

```rust
impl TaskManager {
    // ... (giữ nguyên code trước)

    /// Lấy danh sách tasks chưa hoàn thành
    pub fn get_pending_tasks(&self) -> Vec<&Task> {
        self.tasks.values()
            .filter(|task| !task.completed)
            .collect()
    }

    /// Lấy danh sách tasks đã hoàn thành
    pub fn get_completed_tasks(&self) -> Vec<&Task> {
        self.tasks.values()
            .filter(|task| task.completed)
            .collect()
    }

    /// Lấy danh sách tasks quá hạn
    pub fn get_overdue_tasks(&self) -> Vec<&Task> {
        self.tasks.values()
            .filter(|task| task.is_overdue())
            .collect()
    }

    /// Lấy tasks theo priority
    pub fn get_tasks_by_priority(&self, priority: Priority) -> Vec<&Task> {
        self.tasks.values()
            .filter(|task| task.priority == priority)
            .collect()
    }

    /// Lấy tasks có tag cụ thể
    pub fn get_tasks_by_tag(&self, tag: &str) -> Vec<&Task> {
        self.tasks.values()
            .filter(|task| task.has_tag(tag))
            .collect()
    }
}
```

**Giải thích Iterator pattern:**

```rust
self.tasks.values()      // Iterator qua tất cả Task
    .filter(|task| ...)  // Giữ lại những task thỏa điều kiện
    .collect()           // Thu thập thành Vec
```

Đây là **functional programming** style trong Rust - rất phổ biến và hiệu quả.

---

### Bước 9: Cập nhật main.rs

**Sửa file:** `src/main.rs`

```rust
mod task;
mod task_manager;

use task::Priority;
use task_manager::TaskManager;

fn main() {
    // Tạo TaskManager mới
    let mut manager = TaskManager::new();

    println!("=== TASK MANAGER DEMO ===\n");

    // Test: Add tasks
    println!("1. Thêm tasks:");
    let id1 = manager.add_task(
        "Học Rust".into(),
        "Hoàn thành Module 2".into()
    ).expect("Không thể tạo task");
    println!("   Đã tạo task với ID: {}", id1);

    let id2 = manager.add_task_with_priority(
        "Viết báo cáo".into(),
        "Deadline cuối tuần".into(),
        Priority::High
    ).expect("Không thể tạo task");
    println!("   Đã tạo task với ID: {}", id2);

    let id3 = manager.add_task(
        "Đọc sách".into(),
        "Clean Code".into()
    ).expect("Không thể tạo task");
    println!("   Đã tạo task với ID: {}", id3);

    // Test: Title rỗng
    println!("\n2. Test validation:");
    match manager.add_task("   ".into(), "Empty title".into()) {
        Ok(_) => println!("   Không nên xảy ra!"),
        Err(e) => println!("   Lỗi như mong đợi: {}", e),
    }

    // Test: Read
    println!("\n3. Đọc task:");
    if let Some(task) = manager.get_task(id1) {
        println!("   Task {}: {} - {}", task.id, task.title, task.priority.as_str());
    }

    // Test: Update
    println!("\n4. Cập nhật task:");
    manager.update_task(id1, Some("Học Rust nâng cao".into()), None)
        .expect("Không thể cập nhật");
    if let Some(task) = manager.get_task(id1) {
        println!("   Đã đổi title: {}", task.title);
    }

    // Test: Toggle complete
    println!("\n5. Toggle complete:");
    let new_status = manager.toggle_complete(id2).expect("Không thể toggle");
    println!("   Task {} completed: {}", id2, new_status);

    // Test: Add tags
    println!("\n6. Thêm tags:");
    manager.add_tag(id1, "rust".into()).unwrap();
    manager.add_tag(id1, "learning".into()).unwrap();
    if let Some(task) = manager.get_task(id1) {
        println!("   Task {} có tags: {:?}", id1, task.tags);
    }

    // Test: List all tasks
    println!("\n7. Danh sách tất cả tasks:");
    for task in manager.get_all_tasks_sorted() {
        println!("   {} {} [{}] {}",
            task.status_emoji(),
            task.priority.emoji(),
            task.id,
            task.title
        );
    }

    // Test: Filter
    println!("\n8. Tasks chưa hoàn thành:");
    for task in manager.get_pending_tasks() {
        println!("   [{}] {}", task.id, task.title);
    }

    // Test: Delete
    println!("\n9. Xóa task:");
    let deleted = manager.delete_task(id3).expect("Không thể xóa");
    println!("   Đã xóa: {} (ID: {})", deleted.title, deleted.id);

    // Test: Task không tồn tại
    println!("\n10. Xóa task không tồn tại:");
    match manager.delete_task(999) {
        Ok(_) => println!("   Không nên xảy ra!"),
        Err(e) => println!("   Lỗi như mong đợi: {}", e),
    }

    // Summary
    println!("\n=== TỔNG KẾT ===");
    println!("Tổng số tasks: {}", manager.task_count());
    println!("Đã hoàn thành: {}", manager.get_completed_tasks().len());
    println!("Chưa hoàn thành: {}", manager.get_pending_tasks().len());
}
```

**Giải thích:**

1. **`.expect("message")`:** Unwrap Result/Option, panic với message nếu lỗi
2. **`.unwrap()`:** Tương tự expect nhưng không có message
3. **`"string".into()`:** Chuyển &str thành String (shorthand cho `String::from()`)

---

### Bước 10: Chạy thử

```bash
cargo run
```

**Kết quả mong đợi:**
```
=== TASK MANAGER DEMO ===

1. Thêm tasks:
   Đã tạo task với ID: 1
   Đã tạo task với ID: 2
   Đã tạo task với ID: 3

2. Test validation:
   Lỗi như mong đợi: Tiêu đề không được để trống

3. Đọc task:
   Task 1: Học Rust - Medium

4. Cập nhật task:
   Đã đổi title: Học Rust nâng cao

5. Toggle complete:
   Task 2 completed: true

6. Thêm tags:
   Task 1 có tags: ["rust", "learning"]

7. Danh sách tất cả tasks:
   ⬜ 🟡 [1] Học Rust nâng cao
   ✅ 🟠 [2] Viết báo cáo
   ⬜ 🟡 [3] Đọc sách

8. Tasks chưa hoàn thành:
   [1] Học Rust nâng cao
   [3] Đọc sách

9. Xóa task:
   Đã xóa: Đọc sách (ID: 3)

10. Xóa task không tồn tại:
   Lỗi như mong đợi: Task với ID 999 không tồn tại

=== TỔNG KẾT ===
Tổng số tasks: 2
Đã hoàn thành: 1
Chưa hoàn thành: 1
```

---

## Code hoàn chỉnh của Module 2

### File: `src/task_manager.rs`

```rust
use std::collections::HashMap;
use crate::task::{Task, Priority};

/// Struct quản lý collection các tasks
pub struct TaskManager {
    tasks: HashMap<u32, Task>,
    next_id: u32,
}

impl TaskManager {
    /// Tạo TaskManager mới, rỗng
    pub fn new() -> Self {
        TaskManager {
            tasks: HashMap::new(),
            next_id: 1,
        }
    }

    /// Trả về số lượng tasks
    pub fn task_count(&self) -> usize {
        self.tasks.len()
    }

    /// Kiểm tra có task nào không
    pub fn is_empty(&self) -> bool {
        self.tasks.is_empty()
    }

    // ===== CREATE =====

    /// Thêm task mới với title và description
    pub fn add_task(&mut self, title: String, description: String) -> Result<u32, String> {
        if title.trim().is_empty() {
            return Err(String::from("Tiêu đề không được để trống"));
        }

        let id = self.next_id;
        let task = Task::new(id, title, description);
        self.tasks.insert(id, task);
        self.next_id += 1;

        Ok(id)
    }

    /// Thêm task mới với priority
    pub fn add_task_with_priority(
        &mut self,
        title: String,
        description: String,
        priority: Priority,
    ) -> Result<u32, String> {
        if title.trim().is_empty() {
            return Err(String::from("Tiêu đề không được để trống"));
        }

        let id = self.next_id;
        let task = Task::new(id, title, description).with_priority(priority);
        self.tasks.insert(id, task);
        self.next_id += 1;

        Ok(id)
    }

    // ===== READ =====

    /// Lấy task theo ID
    pub fn get_task(&self, id: u32) -> Option<&Task> {
        self.tasks.get(&id)
    }

    /// Lấy mutable reference đến task theo ID
    pub fn get_task_mut(&mut self, id: u32) -> Option<&mut Task> {
        self.tasks.get_mut(&id)
    }

    /// Lấy tất cả tasks
    pub fn get_all_tasks(&self) -> Vec<&Task> {
        self.tasks.values().collect()
    }

    /// Lấy tất cả tasks, sắp xếp theo ID
    pub fn get_all_tasks_sorted(&self) -> Vec<&Task> {
        let mut tasks: Vec<&Task> = self.tasks.values().collect();
        tasks.sort_by_key(|t| t.id);
        tasks
    }

    // ===== UPDATE =====

    /// Cập nhật title và/hoặc description của task
    pub fn update_task(
        &mut self,
        id: u32,
        title: Option<String>,
        description: Option<String>,
    ) -> Result<(), String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        if let Some(new_title) = title {
            if new_title.trim().is_empty() {
                return Err(String::from("Tiêu đề không được để trống"));
            }
            task.title = new_title;
        }

        if let Some(new_desc) = description {
            task.description = new_desc;
        }

        Ok(())
    }

    /// Đặt priority cho task
    pub fn set_priority(&mut self, id: u32, priority: Priority) -> Result<(), String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        task.priority = priority;
        Ok(())
    }

    /// Toggle trạng thái completed
    pub fn toggle_complete(&mut self, id: u32) -> Result<bool, String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        task.completed = !task.completed;
        Ok(task.completed)
    }

    /// Đánh dấu task là completed
    pub fn complete_task(&mut self, id: u32) -> Result<(), String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        task.completed = true;
        Ok(())
    }

    /// Đánh dấu task là chưa completed
    pub fn uncomplete_task(&mut self, id: u32) -> Result<(), String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        task.completed = false;
        Ok(())
    }

    /// Thêm tag vào task
    pub fn add_tag(&mut self, id: u32, tag: String) -> Result<(), String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        task.add_tag(tag);
        Ok(())
    }

    /// Xóa tag khỏi task
    pub fn remove_tag(&mut self, id: u32, tag: &str) -> Result<(), String> {
        let task = self.tasks.get_mut(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))?;

        task.remove_tag(tag);
        Ok(())
    }

    // ===== DELETE =====

    /// Xóa task theo ID
    pub fn delete_task(&mut self, id: u32) -> Result<Task, String> {
        self.tasks.remove(&id)
            .ok_or_else(|| format!("Task với ID {} không tồn tại", id))
    }

    /// Xóa tất cả tasks đã completed
    pub fn clear_completed(&mut self) -> usize {
        let before = self.tasks.len();
        self.tasks.retain(|_, task| !task.completed);
        before - self.tasks.len()
    }

    // ===== QUERY =====

    /// Lấy danh sách tasks chưa hoàn thành
    pub fn get_pending_tasks(&self) -> Vec<&Task> {
        self.tasks.values()
            .filter(|task| !task.completed)
            .collect()
    }

    /// Lấy danh sách tasks đã hoàn thành
    pub fn get_completed_tasks(&self) -> Vec<&Task> {
        self.tasks.values()
            .filter(|task| task.completed)
            .collect()
    }

    /// Lấy danh sách tasks quá hạn
    pub fn get_overdue_tasks(&self) -> Vec<&Task> {
        self.tasks.values()
            .filter(|task| task.is_overdue())
            .collect()
    }

    /// Lấy tasks theo priority
    pub fn get_tasks_by_priority(&self, priority: Priority) -> Vec<&Task> {
        self.tasks.values()
            .filter(|task| task.priority == priority)
            .collect()
    }

    /// Lấy tasks có tag cụ thể
    pub fn get_tasks_by_tag(&self, tag: &str) -> Vec<&Task> {
        self.tasks.values()
            .filter(|task| task.has_tag(tag))
            .collect()
    }
}
```

---

## Cấu trúc thư mục sau Module 2

```
todo/
├── Cargo.toml
├── src/
│   ├── main.rs        # Entry point, demo code
│   ├── task.rs        # Module 1: Task struct
│   └── task_manager.rs # Module 2: TaskManager
```

---

## Bài tập tự thực hành

1. Thêm method `set_due_date(&mut self, id: u32, due_date: DateTime<Utc>) -> Result<(), String>`
2. Thêm method `search_tasks(&self, query: &str) -> Vec<&Task>` tìm kiếm trong title và description
3. Implement trait `Default` cho TaskManager
4. Thêm method `get_tasks_sorted_by_priority(&self) -> Vec<&Task>` sắp xếp theo priority giảm dần

---

## Tổng kết Module 2

Bạn đã học được:
- Sử dụng `HashMap` để lưu trữ và truy xuất dữ liệu nhanh
- `Result<T, E>` để xử lý lỗi một cách an toàn
- `Option<T>` methods: `ok_or_else`, `?` operator
- Mutable references `&mut` để thay đổi dữ liệu
- Iterator pattern: `filter`, `collect`
- Closures trong Rust `|param| expression`

**Tiếp theo:** Module 3 - File I/O để lưu trữ dữ liệu vào file JSON
