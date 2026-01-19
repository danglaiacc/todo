# Module 1: Mô hình dữ liệu Task

## Mục tiêu
Học cách định nghĩa cấu trúc dữ liệu trong Rust thông qua việc tạo struct `Task` và enum `Priority`.

## Kiến thức Rust cần nắm

### 1.1 Struct trong Rust
**Struct** là cách để nhóm các dữ liệu liên quan lại với nhau.

```rust
// Cú pháp định nghĩa struct
struct TenStruct {
    field1: KieuDuLieu1,
    field2: KieuDuLieu2,
}
```

**Giải thích:**
- `struct` là keyword để khai báo một cấu trúc dữ liệu
- Mỗi field có tên và kiểu dữ liệu
- Các field được phân cách bằng dấu phẩy

### 1.2 Enum trong Rust
**Enum** cho phép định nghĩa một kiểu dữ liệu với các giá trị cố định.

```rust
enum TenEnum {
    GiaTri1,
    GiaTri2,
    GiaTri3,
}
```

**Giải thích:**
- `enum` là keyword để khai báo enumeration
- Mỗi variant là một giá trị có thể có của enum
- Enum trong Rust mạnh hơn nhiều ngôn ngữ khác (có thể chứa dữ liệu)

### 1.3 Derive Macros
Rust cho phép tự động implement các trait thông qua `#[derive()]`:

```rust
#[derive(Debug, Clone, PartialEq)]
struct MyStruct {
    // ...
}
```

**Các derive phổ biến:**
- `Debug`: Cho phép in struct ra console với `{:?}`
- `Clone`: Cho phép tạo bản sao của struct
- `PartialEq`: Cho phép so sánh bằng `==`
- `Serialize`, `Deserialize`: Cho phép chuyển đổi sang/từ JSON (từ thư viện serde)

### 1.4 Option<T>
Rust không có `null`. Thay vào đó, dùng `Option<T>`:

```rust
enum Option<T> {
    Some(T),  // Có giá trị
    None,     // Không có giá trị
}
```

**Ví dụ:**
```rust
let co_gia_tri: Option<i32> = Some(42);
let khong_co: Option<i32> = None;
```

### 1.5 impl Block
Để thêm methods cho struct/enum, dùng `impl`:

```rust
impl TenStruct {
    // Constructor (hàm tạo)
    fn new(param: Type) -> Self {
        TenStruct {
            field: param,
        }
    }

    // Method (có &self)
    fn do_something(&self) {
        // ...
    }
}
```

**Giải thích:**
- `Self` là alias cho kiểu của struct đang implement
- `&self` là tham chiếu đến instance hiện tại (như `this` trong các ngôn ngữ khác)
- `&mut self` nếu cần thay đổi dữ liệu bên trong

---

## Thực hành từng bước

### Bước 1: Chuẩn bị Cargo.toml

**File:** `Cargo.toml`

Mở file `Cargo.toml` và đảm bảo có nội dung sau:

```toml
[package]
name = "todo"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
chrono = { version = "0.4", features = ["serde"] }
```

**Giải thích dependencies:**
- `serde`: Thư viện serialization/deserialization (chuyển đổi struct ↔ JSON)
- `serde_json`: Hỗ trợ định dạng JSON cho serde
- `chrono`: Thư viện xử lý ngày giờ

---

### Bước 2: Tạo file task.rs

**Tạo file mới:** `src/task.rs`

```rust
use chrono::{DateTime, Utc};
use serde::{Deserialize, Serialize};

/// Enum định nghĩa các mức độ ưu tiên của task
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Serialize, Deserialize)]
pub enum Priority {
    Low = 1,
    Medium = 2,
    High = 3,
    Urgent = 4,
}
```

**Giải thích chi tiết:**

1. **`use` statements:**
   - `chrono::{DateTime, Utc}`: Import kiểu DateTime và timezone UTC
   - `serde::{Deserialize, Serialize}`: Import traits để convert sang/từ JSON

2. **Derive macros cho Priority:**
   - `Debug`: In ra được với `println!("{:?}", priority)`
   - `Clone`: Có thể copy giá trị
   - `Copy`: Tự động copy khi gán (vì enum nhỏ, không có dữ liệu heap)
   - `PartialEq, Eq`: So sánh `==` được
   - `PartialOrd, Ord`: So sánh `<`, `>` được (dựa vào giá trị số)
   - `Serialize, Deserialize`: Convert JSON

3. **`= 1, = 2,...`:** Gán giá trị số cho mỗi variant để có thể so sánh

---

### Bước 3: Thêm implementation cho Priority

**Tiếp tục trong file:** `src/task.rs`

Thêm đoạn code sau dưới enum Priority:

```rust
impl Priority {
    /// Chuyển đổi từ string sang Priority
    /// Ví dụ: "high" -> Priority::High
    pub fn from_str(s: &str) -> Option<Priority> {
        match s.to_lowercase().as_str() {
            "low" => Some(Priority::Low),
            "medium" => Some(Priority::Medium),
            "high" => Some(Priority::High),
            "urgent" => Some(Priority::Urgent),
            _ => None,
        }
    }

    /// Chuyển đổi Priority sang string để hiển thị
    pub fn as_str(&self) -> &'static str {
        match self {
            Priority::Low => "Low",
            Priority::Medium => "Medium",
            Priority::High => "High",
            Priority::Urgent => "Urgent",
        }
    }

    /// Trả về emoji tương ứng với priority
    pub fn emoji(&self) -> &'static str {
        match self {
            Priority::Low => "🟢",
            Priority::Medium => "🟡",
            Priority::High => "🟠",
            Priority::Urgent => "🔴",
        }
    }
}
```

**Giải thích chi tiết:**

1. **`&str` vs `String`:**
   - `&str`: String slice, tham chiếu đến chuỗi (không sở hữu)
   - `String`: Owned string, sở hữu dữ liệu trên heap
   - `&'static str`: String slice với lifetime 'static (sống mãi mãi)

2. **`match` expression:**
   - Pattern matching mạnh mẽ trong Rust
   - Phải cover tất cả các cases (exhaustive)
   - `_` là wildcard, match với mọi giá trị còn lại

3. **`to_lowercase()`:** Chuyển string về chữ thường để so sánh không phân biệt hoa/thường

---

### Bước 4: Định nghĩa struct Task

**Tiếp tục trong file:** `src/task.rs`

```rust
/// Struct chính đại diện cho một task
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Task {
    pub id: u32,
    pub title: String,
    pub description: String,
    pub completed: bool,
    pub created_at: DateTime<Utc>,
    pub priority: Priority,
    pub tags: Vec<String>,
    pub due_date: Option<DateTime<Utc>>,
}
```

**Giải thích các field:**

| Field | Kiểu | Giải thích |
|-------|------|------------|
| `id` | `u32` | Số nguyên không dấu 32-bit (0 đến 4,294,967,295) |
| `title` | `String` | Chuỗi owned, có thể thay đổi |
| `description` | `String` | Mô tả chi tiết |
| `completed` | `bool` | true/false |
| `created_at` | `DateTime<Utc>` | Thời gian UTC |
| `priority` | `Priority` | Enum đã định nghĩa ở trên |
| `tags` | `Vec<String>` | Vector (mảng động) các String |
| `due_date` | `Option<DateTime<Utc>>` | Có thể có hoặc không có deadline |

**`pub` keyword:** Public, cho phép truy cập từ bên ngoài module

---

### Bước 5: Implement constructor cho Task

**Tiếp tục trong file:** `src/task.rs`

```rust
impl Task {
    /// Tạo task mới với các giá trị mặc định
    pub fn new(id: u32, title: String, description: String) -> Self {
        Task {
            id,
            title,
            description,
            completed: false,
            created_at: Utc::now(),
            priority: Priority::Medium,
            tags: Vec::new(),
            due_date: None,
        }
    }
}
```

**Giải thích:**
- `-> Self`: Trả về chính kiểu Task
- `Utc::now()`: Lấy thời gian hiện tại theo UTC
- `Vec::new()`: Tạo vector rỗng
- `None`: Không có due_date ban đầu
- Field shorthand: `id,` thay vì `id: id,` khi tên biến trùng tên field

---

### Bước 6: Implement Builder Pattern

**Tiếp tục trong file:** `src/task.rs`

Thêm các methods sau vào impl Task:

```rust
impl Task {
    // ... (giữ nguyên fn new ở trên)

    /// Builder method: đặt priority
    /// Cho phép method chaining: task.with_priority(High).with_tags(...)
    pub fn with_priority(mut self, priority: Priority) -> Self {
        self.priority = priority;
        self
    }

    /// Builder method: đặt tags
    pub fn with_tags(mut self, tags: Vec<String>) -> Self {
        self.tags = tags;
        self
    }

    /// Builder method: đặt due_date
    pub fn with_due_date(mut self, due_date: DateTime<Utc>) -> Self {
        self.due_date = Some(due_date);
        self
    }
}
```

**Giải thích Builder Pattern:**

1. **`mut self`:** Nhận ownership và cho phép thay đổi
2. **`-> Self`:** Trả về chính nó sau khi thay đổi
3. **Method chaining:** Cho phép viết liền như:
   ```rust
   Task::new(1, "Title".into(), "Desc".into())
       .with_priority(Priority::High)
       .with_tags(vec!["urgent".into()])
   ```

---

### Bước 7: Implement Tag Management

**Tiếp tục trong file:** `src/task.rs`

```rust
impl Task {
    // ... (giữ nguyên code trước)

    /// Thêm tag vào task
    pub fn add_tag(&mut self, tag: String) {
        // Chỉ thêm nếu tag chưa tồn tại
        if !self.tags.contains(&tag) {
            self.tags.push(tag);
        }
    }

    /// Xóa tag khỏi task
    pub fn remove_tag(&mut self, tag: &str) {
        // retain giữ lại các phần tử thỏa điều kiện
        self.tags.retain(|t| t != tag);
    }

    /// Kiểm tra task có tag không
    pub fn has_tag(&self, tag: &str) -> bool {
        self.tags.iter().any(|t| t == tag)
    }
}
```

**Giải thích:**

1. **`&mut self`:** Mutable reference, có thể thay đổi self
2. **`contains(&tag)`:** Kiểm tra vector có chứa phần tử không
3. **`retain(|t| ...)`:** Giữ lại phần tử thỏa closure (xóa những cái không thỏa)
4. **`iter().any(|t| ...)`:** Duyệt và kiểm tra có phần tử nào thỏa điều kiện

---

### Bước 8: Implement Utility Methods

**Tiếp tục trong file:** `src/task.rs`

```rust
impl Task {
    // ... (giữ nguyên code trước)

    /// Kiểm tra task có quá hạn không
    /// Task quá hạn khi: có due_date, chưa completed, và due_date < now
    pub fn is_overdue(&self) -> bool {
        if self.completed {
            return false;
        }

        match &self.due_date {
            Some(due) => *due < Utc::now(),
            None => false,
        }
    }

    /// Hiển thị trạng thái task
    pub fn status_emoji(&self) -> &'static str {
        if self.completed {
            "✅"
        } else {
            "⬜"
        }
    }
}
```

**Giải thích:**

1. **`match &self.due_date`:** Match trên reference để không lấy ownership
2. **`*due`:** Dereference để so sánh giá trị
3. **Early return:** `return false;` thoát sớm nếu đã completed

---

### Bước 9: Khai báo module trong main.rs

**Sửa file:** `src/main.rs`

```rust
mod task;

use task::{Task, Priority};

fn main() {
    // Tạo một task đơn giản
    let task1 = Task::new(
        1,
        String::from("Học Rust"),
        String::from("Hoàn thành Module 1"),
    );

    // In thông tin task
    println!("Task 1: {:?}", task1);
    println!("Priority: {}", task1.priority.as_str());
    println!("Status: {}", task1.status_emoji());

    // Tạo task với builder pattern
    let task2 = Task::new(
        2,
        String::from("Viết code"),
        String::from("Implement feature mới"),
    )
    .with_priority(Priority::High)
    .with_tags(vec![String::from("coding"), String::from("rust")]);

    println!("\nTask 2: {:?}", task2);
    println!("Priority: {} {}", task2.priority.emoji(), task2.priority.as_str());
    println!("Tags: {:?}", task2.tags);

    // Test tag management
    let mut task3 = Task::new(3, "Test tags".into(), "Testing".into());
    task3.add_tag("important".into());
    task3.add_tag("work".into());

    println!("\nTask 3 has 'important' tag: {}", task3.has_tag("important"));

    task3.remove_tag("work");
    println!("After removing 'work': {:?}", task3.tags);
}
```

**Giải thích:**

1. **`mod task;`:** Khai báo module task, Rust sẽ tìm file `task.rs`
2. **`use task::{Task, Priority};`:** Import các items cần dùng
3. **`String::from("...")` hoặc `"...".into()`:** Tạo String từ &str
4. **`{:?}`:** Debug format trong println
5. **`vec![...]`:** Macro tạo vector với các phần tử ban đầu

---

### Bước 10: Chạy thử chương trình

Mở terminal và chạy:

```bash
cargo run
```

**Kết quả mong đợi:**
```
Task 1: Task { id: 1, title: "Học Rust", description: "Hoàn thành Module 1", completed: false, created_at: 2024-..., priority: Medium, tags: [], due_date: None }
Priority: Medium
Status: ⬜

Task 2: Task { id: 2, title: "Viết code", description: "Implement feature mới", completed: false, created_at: 2024-..., priority: High, tags: ["coding", "rust"], due_date: None }
Priority: 🟠 High
Tags: ["coding", "rust"]

Task 3 has 'important' tag: true
After removing 'work': ["important"]
```

---

## Code hoàn chỉnh của Module 1

### File: `src/task.rs`

```rust
use chrono::{DateTime, Utc};
use serde::{Deserialize, Serialize};

/// Enum định nghĩa các mức độ ưu tiên của task
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Serialize, Deserialize)]
pub enum Priority {
    Low = 1,
    Medium = 2,
    High = 3,
    Urgent = 4,
}

impl Priority {
    /// Chuyển đổi từ string sang Priority
    pub fn from_str(s: &str) -> Option<Priority> {
        match s.to_lowercase().as_str() {
            "low" => Some(Priority::Low),
            "medium" => Some(Priority::Medium),
            "high" => Some(Priority::High),
            "urgent" => Some(Priority::Urgent),
            _ => None,
        }
    }

    /// Chuyển đổi Priority sang string để hiển thị
    pub fn as_str(&self) -> &'static str {
        match self {
            Priority::Low => "Low",
            Priority::Medium => "Medium",
            Priority::High => "High",
            Priority::Urgent => "Urgent",
        }
    }

    /// Trả về emoji tương ứng với priority
    pub fn emoji(&self) -> &'static str {
        match self {
            Priority::Low => "🟢",
            Priority::Medium => "🟡",
            Priority::High => "🟠",
            Priority::Urgent => "🔴",
        }
    }
}

/// Struct chính đại diện cho một task
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Task {
    pub id: u32,
    pub title: String,
    pub description: String,
    pub completed: bool,
    pub created_at: DateTime<Utc>,
    pub priority: Priority,
    pub tags: Vec<String>,
    pub due_date: Option<DateTime<Utc>>,
}

impl Task {
    /// Tạo task mới với các giá trị mặc định
    pub fn new(id: u32, title: String, description: String) -> Self {
        Task {
            id,
            title,
            description,
            completed: false,
            created_at: Utc::now(),
            priority: Priority::Medium,
            tags: Vec::new(),
            due_date: None,
        }
    }

    /// Builder method: đặt priority
    pub fn with_priority(mut self, priority: Priority) -> Self {
        self.priority = priority;
        self
    }

    /// Builder method: đặt tags
    pub fn with_tags(mut self, tags: Vec<String>) -> Self {
        self.tags = tags;
        self
    }

    /// Builder method: đặt due_date
    pub fn with_due_date(mut self, due_date: DateTime<Utc>) -> Self {
        self.due_date = Some(due_date);
        self
    }

    /// Thêm tag vào task
    pub fn add_tag(&mut self, tag: String) {
        if !self.tags.contains(&tag) {
            self.tags.push(tag);
        }
    }

    /// Xóa tag khỏi task
    pub fn remove_tag(&mut self, tag: &str) {
        self.tags.retain(|t| t != tag);
    }

    /// Kiểm tra task có tag không
    pub fn has_tag(&self, tag: &str) -> bool {
        self.tags.iter().any(|t| t == tag)
    }

    /// Kiểm tra task có quá hạn không
    pub fn is_overdue(&self) -> bool {
        if self.completed {
            return false;
        }

        match &self.due_date {
            Some(due) => *due < Utc::now(),
            None => false,
        }
    }

    /// Hiển thị trạng thái task
    pub fn status_emoji(&self) -> &'static str {
        if self.completed {
            "✅"
        } else {
            "⬜"
        }
    }
}
```

### File: `src/main.rs`

```rust
mod task;

use task::{Task, Priority};

fn main() {
    // Tạo một task đơn giản
    let task1 = Task::new(
        1,
        String::from("Học Rust"),
        String::from("Hoàn thành Module 1"),
    );

    println!("Task 1: {:?}", task1);
    println!("Priority: {}", task1.priority.as_str());
    println!("Status: {}", task1.status_emoji());

    // Tạo task với builder pattern
    let task2 = Task::new(
        2,
        String::from("Viết code"),
        String::from("Implement feature mới"),
    )
    .with_priority(Priority::High)
    .with_tags(vec![String::from("coding"), String::from("rust")]);

    println!("\nTask 2: {:?}", task2);
    println!("Priority: {} {}", task2.priority.emoji(), task2.priority.as_str());
    println!("Tags: {:?}", task2.tags);

    // Test tag management
    let mut task3 = Task::new(3, "Test tags".into(), "Testing".into());
    task3.add_tag("important".into());
    task3.add_tag("work".into());

    println!("\nTask 3 has 'important' tag: {}", task3.has_tag("important"));

    task3.remove_tag("work");
    println!("After removing 'work': {:?}", task3.tags);
}
```

---

## Bài tập tự thực hành

1. Thêm method `toggle_complete(&mut self)` để đổi trạng thái completed
2. Thêm method `days_until_due(&self) -> Option<i64>` trả về số ngày còn lại đến deadline
3. Implement `Display` trait cho Task để có thể dùng `println!("{}", task)`

---

## Tổng kết Module 1

Bạn đã học được:
- Cách định nghĩa `struct` và `enum` trong Rust
- Sử dụng derive macros (`Debug`, `Clone`, `Serialize`,...)
- Implement methods với `impl` block
- Builder pattern cho phép method chaining
- Làm việc với `Option<T>` thay cho null
- Pattern matching với `match`
- Ownership và borrowing cơ bản (`&self`, `&mut self`, `mut self`)

**Tiếp theo:** Module 2 - TaskManager để quản lý collection nhiều tasks
