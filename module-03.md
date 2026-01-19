# Module 3: Lưu trữ File (File I/O)

## Mục tiêu
Học cách lưu và đọc dữ liệu tasks từ file JSON, bao gồm xử lý lỗi file I/O.

## Điều kiện tiên quyết
- Hoàn thành Module 1 (`src/task.rs`)
- Hoàn thành Module 2 (`src/task_manager.rs`)

## Kiến thức Rust cần nắm

### 3.1 std::fs Module
Rust cung cấp module `std::fs` để làm việc với file system.

```rust
use std::fs;

// Ghi string vào file
fs::write("path/to/file.txt", "content")?;

// Đọc file thành String
let content = fs::read_to_string("path/to/file.txt")?;

// Kiểm tra file tồn tại
let exists = Path::new("path").exists();
```

### 3.2 std::path::Path và PathBuf
```rust
use std::path::{Path, PathBuf};

// Path: immutable reference đến path (như &str)
let path = Path::new("folder/file.txt");
println!("Exists: {}", path.exists());
println!("Is file: {}", path.is_file());
println!("Extension: {:?}", path.extension());

// PathBuf: owned path (như String)
let mut path_buf = PathBuf::from("folder");
path_buf.push("file.txt");  // folder/file.txt
```

### 3.3 Serde - Serialization/Deserialization
**Serde** là thư viện serialization phổ biến nhất trong Rust.

```rust
use serde::{Serialize, Deserialize};
use serde_json;

#[derive(Serialize, Deserialize)]
struct Person {
    name: String,
    age: u32,
}

// Struct → JSON String
let person = Person { name: "Alice".into(), age: 30 };
let json = serde_json::to_string(&person)?;      // Compact
let json = serde_json::to_string_pretty(&person)?; // Pretty-printed

// JSON String → Struct
let person: Person = serde_json::from_str(&json)?;
```

### 3.4 Error Propagation với ?
Operator `?` tự động propagate errors:

```rust
fn read_and_parse() -> Result<Person, Box<dyn std::error::Error>> {
    let content = fs::read_to_string("data.json")?;  // Propagate nếu lỗi đọc file
    let person: Person = serde_json::from_str(&content)?;  // Propagate nếu lỗi parse
    Ok(person)
}
```

### 3.5 map_err - Chuyển đổi Error
```rust
// Chuyển một loại error sang loại khác
let content = fs::read_to_string("file.txt")
    .map_err(|e| format!("Lỗi đọc file: {}", e))?;

// Hữu ích khi muốn thống nhất error type
```

### 3.6 Associated Function vs Method
```rust
impl MyStruct {
    // Associated function (không có self) - gọi bằng MyStruct::new()
    fn new() -> Self { ... }

    // Associated function khác
    fn load_from_file(path: &str) -> Result<Self, Error> { ... }

    // Method (có &self hoặc &mut self) - gọi bằng instance.method()
    fn save(&self, path: &str) -> Result<(), Error> { ... }
}
```

---

## Thực hành từng bước

### Bước 1: Thêm field data_file vào TaskManager

**Sửa file:** `src/task_manager.rs`

Thêm field `data_file` và cập nhật imports:

```rust
use std::collections::HashMap;
use std::fs;
use std::path::Path;
use crate::task::{Task, Priority};

/// Struct quản lý collection các tasks
pub struct TaskManager {
    tasks: HashMap<u32, Task>,
    next_id: u32,
    /// Đường dẫn file lưu dữ liệu
    data_file: String,
}
```

**Giải thích:**
- Import thêm `std::fs` để làm việc với file
- Import `std::path::Path` để kiểm tra file tồn tại
- `data_file: String`: Lưu đường dẫn file JSON

---

### Bước 2: Cập nhật constructor

**Sửa trong file:** `src/task_manager.rs`

Tìm function `new()` và sửa thành:

```rust
impl TaskManager {
    /// Tạo TaskManager mới với đường dẫn file mặc định
    pub fn new() -> Self {
        TaskManager {
            tasks: HashMap::new(),
            next_id: 1,
            data_file: String::from("tasks.json"),
        }
    }

    /// Tạo TaskManager mới với đường dẫn file tùy chỉnh
    pub fn with_file(data_file: String) -> Self {
        TaskManager {
            tasks: HashMap::new(),
            next_id: 1,
            data_file,
        }
    }

    /// Lấy đường dẫn file hiện tại
    pub fn data_file(&self) -> &str {
        &self.data_file
    }

    /// Đặt đường dẫn file mới
    pub fn set_data_file(&mut self, path: String) {
        self.data_file = path;
    }

    // ... (giữ nguyên các methods khác)
}
```

**Giải thích:**
- `new()`: Constructor mặc định, dùng file "tasks.json"
- `with_file()`: Constructor cho phép chỉ định file khác
- Getter và setter cho data_file

---

### Bước 3: Implement save_to_file

**Thêm vào cuối impl TaskManager trong file:** `src/task_manager.rs`

```rust
impl TaskManager {
    // ... (giữ nguyên code trước)

    // ===== FILE I/O =====

    /// Lưu tất cả tasks vào file JSON
    pub fn save_to_file(&self) -> Result<(), String> {
        // Chuyển HashMap values thành Vec để serialize
        let tasks_vec: Vec<&Task> = self.tasks.values().collect();

        // Serialize thành JSON với format đẹp
        let json = serde_json::to_string_pretty(&tasks_vec)
            .map_err(|e| format!("Lỗi serialize JSON: {}", e))?;

        // Ghi vào file
        fs::write(&self.data_file, json)
            .map_err(|e| format!("Lỗi ghi file '{}': {}", self.data_file, e))?;

        Ok(())
    }

    /// Lưu vào file với đường dẫn tùy chỉnh
    pub fn save_to_path(&self, path: &str) -> Result<(), String> {
        let tasks_vec: Vec<&Task> = self.tasks.values().collect();

        let json = serde_json::to_string_pretty(&tasks_vec)
            .map_err(|e| format!("Lỗi serialize JSON: {}", e))?;

        fs::write(path, json)
            .map_err(|e| format!("Lỗi ghi file '{}': {}", path, e))?;

        Ok(())
    }
}
```

**Giải thích chi tiết:**

1. **`self.tasks.values().collect()`:**
   - `values()`: Iterator qua tất cả Task
   - `collect()`: Thu thập thành `Vec<&Task>`
   - HashMap không serialize trực tiếp được, cần chuyển thành array

2. **`serde_json::to_string_pretty(&tasks_vec)`:**
   - Serialize thành JSON string có indent đẹp
   - Trả về `Result<String, serde_json::Error>`

3. **`.map_err(|e| format!(...))?`:**
   - Chuyển `serde_json::Error` thành `String`
   - `?` propagate error nếu có

4. **`fs::write(&self.data_file, json)`:**
   - Ghi string vào file
   - Tạo file mới nếu chưa tồn tại
   - Ghi đè nếu đã tồn tại

---

### Bước 4: Implement load_from_file

**Tiếp tục trong file:** `src/task_manager.rs`

```rust
impl TaskManager {
    // ... (giữ nguyên code trước)

    /// Đọc tasks từ file JSON và tạo TaskManager mới
    pub fn load_from_file(data_file: String) -> Result<Self, String> {
        let path = Path::new(&data_file);

        // Nếu file không tồn tại, trả về manager rỗng
        if !path.exists() {
            return Ok(TaskManager::with_file(data_file));
        }

        // Đọc nội dung file
        let json = fs::read_to_string(&data_file)
            .map_err(|e| format!("Lỗi đọc file '{}': {}", data_file, e))?;

        // Nếu file rỗng, trả về manager rỗng
        if json.trim().is_empty() {
            return Ok(TaskManager::with_file(data_file));
        }

        // Parse JSON thành Vec<Task>
        let tasks_vec: Vec<Task> = serde_json::from_str(&json)
            .map_err(|e| format!("Lỗi parse JSON trong '{}': {}", data_file, e))?;

        // Tạo TaskManager và thêm tasks vào
        let mut manager = TaskManager::with_file(data_file);

        for task in tasks_vec {
            let id = task.id;
            manager.tasks.insert(id, task);

            // Cập nhật next_id để tránh trùng ID
            if id >= manager.next_id {
                manager.next_id = id + 1;
            }
        }

        Ok(manager)
    }

    /// Tải lại dữ liệu từ file (reload)
    pub fn reload(&mut self) -> Result<(), String> {
        let loaded = TaskManager::load_from_file(self.data_file.clone())?;
        self.tasks = loaded.tasks;
        self.next_id = loaded.next_id;
        Ok(())
    }
}
```

**Giải thích chi tiết:**

1. **`Path::new(&data_file).exists()`:**
   - Kiểm tra file có tồn tại không
   - Nếu không, trả về manager rỗng (không phải error)

2. **`fs::read_to_string(&data_file)`:**
   - Đọc toàn bộ file thành String
   - Trả về `Result<String, io::Error>`

3. **`serde_json::from_str(&json)`:**
   - Parse JSON string thành `Vec<Task>`
   - Rust tự suy ra type từ annotation `Vec<Task>`

4. **Tính toán `next_id`:**
   ```rust
   if id >= manager.next_id {
       manager.next_id = id + 1;
   }
   ```
   - Đảm bảo next_id lớn hơn tất cả ID hiện có
   - Tránh trùng ID khi thêm task mới

5. **`reload(&mut self)`:**
   - Đọc lại từ file, ghi đè dữ liệu hiện tại
   - Hữu ích khi file bị thay đổi từ bên ngoài

---

### Bước 5: Implement auto-save wrappers

**Tiếp tục trong file:** `src/task_manager.rs`

```rust
impl TaskManager {
    // ... (giữ nguyên code trước)

    // ===== AUTO-SAVE WRAPPERS =====
    // Các methods này thực hiện operation và tự động save

    /// Thêm task và tự động save
    pub fn add_task_and_save(
        &mut self,
        title: String,
        description: String,
    ) -> Result<u32, String> {
        let id = self.add_task(title, description)?;
        self.save_to_file()?;
        Ok(id)
    }

    /// Thêm task với priority và tự động save
    pub fn add_task_with_priority_and_save(
        &mut self,
        title: String,
        description: String,
        priority: Priority,
    ) -> Result<u32, String> {
        let id = self.add_task_with_priority(title, description, priority)?;
        self.save_to_file()?;
        Ok(id)
    }

    /// Cập nhật task và tự động save
    pub fn update_task_and_save(
        &mut self,
        id: u32,
        title: Option<String>,
        description: Option<String>,
    ) -> Result<(), String> {
        self.update_task(id, title, description)?;
        self.save_to_file()?;
        Ok(())
    }

    /// Toggle complete và tự động save
    pub fn toggle_complete_and_save(&mut self, id: u32) -> Result<bool, String> {
        let status = self.toggle_complete(id)?;
        self.save_to_file()?;
        Ok(status)
    }

    /// Xóa task và tự động save
    pub fn delete_task_and_save(&mut self, id: u32) -> Result<Task, String> {
        let task = self.delete_task(id)?;
        self.save_to_file()?;
        Ok(task)
    }

    /// Set priority và tự động save
    pub fn set_priority_and_save(
        &mut self,
        id: u32,
        priority: Priority,
    ) -> Result<(), String> {
        self.set_priority(id, priority)?;
        self.save_to_file()?;
        Ok(())
    }

    /// Thêm tag và tự động save
    pub fn add_tag_and_save(&mut self, id: u32, tag: String) -> Result<(), String> {
        self.add_tag(id, tag)?;
        self.save_to_file()?;
        Ok(())
    }

    /// Xóa tag và tự động save
    pub fn remove_tag_and_save(&mut self, id: u32, tag: &str) -> Result<(), String> {
        self.remove_tag(id, tag)?;
        self.save_to_file()?;
        Ok(())
    }
}
```

**Giải thích:**
- Mỗi `*_and_save` method:
  1. Gọi method gốc (có `?` để propagate error nếu thất bại)
  2. Gọi `save_to_file()` (có `?` để propagate error nếu thất bại)
  3. Trả về kết quả

- Lợi ích:
  - Đảm bảo dữ liệu luôn được lưu sau mỗi thay đổi
  - Code gọn gàng hơn ở caller

---

### Bước 6: Cập nhật main.rs để test File I/O

**Sửa file:** `src/main.rs`

```rust
mod task;
mod task_manager;

use task::Priority;
use task_manager::TaskManager;

fn main() {
    println!("=== FILE I/O DEMO ===\n");

    // Test 1: Tạo manager và thêm tasks
    println!("1. Tạo TaskManager và thêm tasks:");
    let mut manager = TaskManager::new();  // Sẽ dùng file "tasks.json"

    manager.add_task("Học Rust".into(), "Module 3 - File I/O".into()).unwrap();
    manager.add_task_with_priority(
        "Viết báo cáo".into(),
        "Deadline cuối tuần".into(),
        Priority::High
    ).unwrap();
    manager.add_task("Đọc sách".into(), "Clean Code".into()).unwrap();

    // Thêm tags cho task 1
    manager.add_tag(1, "rust".into()).unwrap();
    manager.add_tag(1, "learning".into()).unwrap();

    // Complete task 2
    manager.toggle_complete(2).unwrap();

    println!("   Đã tạo {} tasks", manager.task_count());

    // Test 2: Save to file
    println!("\n2. Lưu vào file:");
    match manager.save_to_file() {
        Ok(_) => println!("   Đã lưu vào '{}'", manager.data_file()),
        Err(e) => println!("   Lỗi: {}", e),
    }

    // Test 3: Hiển thị tasks trước khi load
    println!("\n3. Tasks hiện tại:");
    for task in manager.get_all_tasks_sorted() {
        println!("   {} {} [{}] {} {:?}",
            task.status_emoji(),
            task.priority.emoji(),
            task.id,
            task.title,
            task.tags
        );
    }

    // Test 4: Load từ file
    println!("\n4. Load từ file (tạo manager mới):");
    match TaskManager::load_from_file("tasks.json".into()) {
        Ok(loaded_manager) => {
            println!("   Đã load {} tasks từ file", loaded_manager.task_count());

            println!("\n5. Tasks sau khi load:");
            for task in loaded_manager.get_all_tasks_sorted() {
                println!("   {} {} [{}] {} {:?}",
                    task.status_emoji(),
                    task.priority.emoji(),
                    task.id,
                    task.title,
                    task.tags
                );
            }

            // Kiểm tra dữ liệu được giữ nguyên
            if let Some(task) = loaded_manager.get_task(1) {
                println!("\n6. Verify task 1:");
                println!("   Title: {}", task.title);
                println!("   Tags: {:?}", task.tags);
                println!("   Priority: {}", task.priority.as_str());
            }
        }
        Err(e) => println!("   Lỗi load: {}", e),
    }

    // Test 5: Auto-save methods
    println!("\n7. Test auto-save:");
    let mut manager2 = TaskManager::load_from_file("tasks.json".into()).unwrap();

    // Thêm task mới với auto-save
    match manager2.add_task_and_save("Task mới".into(), "Được tạo với auto-save".into()) {
        Ok(id) => println!("   Đã thêm task {} và auto-save", id),
        Err(e) => println!("   Lỗi: {}", e),
    }

    // Toggle complete với auto-save
    match manager2.toggle_complete_and_save(1) {
        Ok(status) => println!("   Task 1 completed: {} (auto-saved)", status),
        Err(e) => println!("   Lỗi: {}", e),
    }

    // Test 6: Load file không tồn tại
    println!("\n8. Load file không tồn tại:");
    match TaskManager::load_from_file("nonexistent.json".into()) {
        Ok(m) => println!("   Manager rỗng được tạo với {} tasks", m.task_count()),
        Err(e) => println!("   Lỗi: {}", e),
    }

    // Final: Hiển thị nội dung file JSON
    println!("\n9. Nội dung file tasks.json:");
    match std::fs::read_to_string("tasks.json") {
        Ok(content) => {
            // Chỉ hiển thị 500 ký tự đầu
            let preview: String = content.chars().take(800).collect();
            println!("{}", preview);
            if content.len() > 800 {
                println!("... (truncated)");
            }
        }
        Err(e) => println!("   Không thể đọc file: {}", e),
    }
}
```

---

### Bước 7: Chạy thử

```bash
cargo run
```

**Kết quả mong đợi:**
```
=== FILE I/O DEMO ===

1. Tạo TaskManager và thêm tasks:
   Đã tạo 3 tasks

2. Lưu vào file:
   Đã lưu vào 'tasks.json'

3. Tasks hiện tại:
   ⬜ 🟡 [1] Học Rust ["rust", "learning"]
   ✅ 🟠 [2] Viết báo cáo []
   ⬜ 🟡 [3] Đọc sách []

4. Load từ file (tạo manager mới):
   Đã load 3 tasks từ file

5. Tasks sau khi load:
   ⬜ 🟡 [1] Học Rust ["rust", "learning"]
   ✅ 🟠 [2] Viết báo cáo []
   ⬜ 🟡 [3] Đọc sách []

6. Verify task 1:
   Title: Học Rust
   Tags: ["rust", "learning"]
   Priority: Medium

7. Test auto-save:
   Đã thêm task 4 và auto-save
   Task 1 completed: true (auto-saved)

8. Load file không tồn tại:
   Manager rỗng được tạo với 0 tasks

9. Nội dung file tasks.json:
[
  {
    "id": 1,
    "title": "Học Rust",
    "description": "Module 3 - File I/O",
    "completed": true,
    "created_at": "2024-...",
    "priority": "Medium",
    "tags": ["rust", "learning"],
    "due_date": null
  },
  ...
]
```

---

## Xử lý các trường hợp đặc biệt

### File rỗng
```rust
// Trong load_from_file
if json.trim().is_empty() {
    return Ok(TaskManager::with_file(data_file));
}
```

### File không tồn tại
```rust
// Trong load_from_file
if !path.exists() {
    return Ok(TaskManager::with_file(data_file));
}
```

### JSON không hợp lệ
```rust
// serde_json::from_str sẽ trả về Error
// map_err chuyển thành String để hiển thị cho user
```

---

## Code hoàn chỉnh của Module 3

### Phần thêm vào `src/task_manager.rs`

```rust
use std::collections::HashMap;
use std::fs;
use std::path::Path;
use crate::task::{Task, Priority};

pub struct TaskManager {
    tasks: HashMap<u32, Task>,
    next_id: u32,
    data_file: String,
}

impl TaskManager {
    // ===== CONSTRUCTORS =====

    pub fn new() -> Self {
        TaskManager {
            tasks: HashMap::new(),
            next_id: 1,
            data_file: String::from("tasks.json"),
        }
    }

    pub fn with_file(data_file: String) -> Self {
        TaskManager {
            tasks: HashMap::new(),
            next_id: 1,
            data_file,
        }
    }

    pub fn data_file(&self) -> &str {
        &self.data_file
    }

    pub fn set_data_file(&mut self, path: String) {
        self.data_file = path;
    }

    // ... (giữ nguyên tất cả CRUD methods từ Module 2)

    // ===== FILE I/O =====

    pub fn save_to_file(&self) -> Result<(), String> {
        let tasks_vec: Vec<&Task> = self.tasks.values().collect();

        let json = serde_json::to_string_pretty(&tasks_vec)
            .map_err(|e| format!("Lỗi serialize JSON: {}", e))?;

        fs::write(&self.data_file, json)
            .map_err(|e| format!("Lỗi ghi file '{}': {}", self.data_file, e))?;

        Ok(())
    }

    pub fn save_to_path(&self, path: &str) -> Result<(), String> {
        let tasks_vec: Vec<&Task> = self.tasks.values().collect();

        let json = serde_json::to_string_pretty(&tasks_vec)
            .map_err(|e| format!("Lỗi serialize JSON: {}", e))?;

        fs::write(path, json)
            .map_err(|e| format!("Lỗi ghi file '{}': {}", path, e))?;

        Ok(())
    }

    pub fn load_from_file(data_file: String) -> Result<Self, String> {
        let path = Path::new(&data_file);

        if !path.exists() {
            return Ok(TaskManager::with_file(data_file));
        }

        let json = fs::read_to_string(&data_file)
            .map_err(|e| format!("Lỗi đọc file '{}': {}", data_file, e))?;

        if json.trim().is_empty() {
            return Ok(TaskManager::with_file(data_file));
        }

        let tasks_vec: Vec<Task> = serde_json::from_str(&json)
            .map_err(|e| format!("Lỗi parse JSON trong '{}': {}", data_file, e))?;

        let mut manager = TaskManager::with_file(data_file);

        for task in tasks_vec {
            let id = task.id;
            manager.tasks.insert(id, task);

            if id >= manager.next_id {
                manager.next_id = id + 1;
            }
        }

        Ok(manager)
    }

    pub fn reload(&mut self) -> Result<(), String> {
        let loaded = TaskManager::load_from_file(self.data_file.clone())?;
        self.tasks = loaded.tasks;
        self.next_id = loaded.next_id;
        Ok(())
    }

    // ===== AUTO-SAVE WRAPPERS =====

    pub fn add_task_and_save(&mut self, title: String, description: String) -> Result<u32, String> {
        let id = self.add_task(title, description)?;
        self.save_to_file()?;
        Ok(id)
    }

    pub fn add_task_with_priority_and_save(
        &mut self,
        title: String,
        description: String,
        priority: Priority,
    ) -> Result<u32, String> {
        let id = self.add_task_with_priority(title, description, priority)?;
        self.save_to_file()?;
        Ok(id)
    }

    pub fn update_task_and_save(
        &mut self,
        id: u32,
        title: Option<String>,
        description: Option<String>,
    ) -> Result<(), String> {
        self.update_task(id, title, description)?;
        self.save_to_file()?;
        Ok(())
    }

    pub fn toggle_complete_and_save(&mut self, id: u32) -> Result<bool, String> {
        let status = self.toggle_complete(id)?;
        self.save_to_file()?;
        Ok(status)
    }

    pub fn delete_task_and_save(&mut self, id: u32) -> Result<Task, String> {
        let task = self.delete_task(id)?;
        self.save_to_file()?;
        Ok(task)
    }

    pub fn set_priority_and_save(&mut self, id: u32, priority: Priority) -> Result<(), String> {
        self.set_priority(id, priority)?;
        self.save_to_file()?;
        Ok(())
    }

    pub fn add_tag_and_save(&mut self, id: u32, tag: String) -> Result<(), String> {
        self.add_tag(id, tag)?;
        self.save_to_file()?;
        Ok(())
    }

    pub fn remove_tag_and_save(&mut self, id: u32, tag: &str) -> Result<(), String> {
        self.remove_tag(id, tag)?;
        self.save_to_file()?;
        Ok(())
    }
}
```

---

## Cấu trúc thư mục sau Module 3

```
todo/
├── Cargo.toml
├── tasks.json          # File dữ liệu (được tạo khi chạy)
├── src/
│   ├── main.rs
│   ├── task.rs         # Module 1
│   └── task_manager.rs # Module 2 + 3
```

---

## Bài tập tự thực hành

1. Thêm method `backup(&self, backup_path: &str) -> Result<(), String>` để sao lưu file hiện tại
2. Thêm method `export_to_json(&self) -> String` trả về JSON string (không ghi file)
3. Xử lý case file JSON bị corrupt một phần (ví dụ: thiếu dấu `]` cuối)
4. Implement `From<io::Error>` và `From<serde_json::Error>` cho custom error type

---

## Tổng kết Module 3

Bạn đã học được:
- Sử dụng `std::fs` để đọc/ghi file
- `std::path::Path` để kiểm tra file tồn tại
- Serialize/Deserialize với Serde (`to_string_pretty`, `from_str`)
- `map_err` để chuyển đổi error types
- Error propagation với `?` operator
- Pattern: Auto-save wrappers

**Tiếp theo:** Module 4 - CLI Interface để người dùng tương tác với ứng dụng qua command line
