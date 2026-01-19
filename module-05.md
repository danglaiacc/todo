# Module 5: Error Handling

## Mục tiêu
Xây dựng hệ thống xử lý lỗi chuyên nghiệp với custom error types, giúp code rõ ràng và dễ maintain.

## Điều kiện tiên quyết
- Hoàn thành Module 1-4

## Thay đổi so với các Module trước
Module này sẽ **refactor** code từ việc sử dụng `Result<T, String>` sang `Result<T, TaskError>` với custom error enum.

## Kiến thức Rust cần nắm

### 5.1 Custom Error Type
Rust khuyến khích tạo custom error types thay vì dùng String.

```rust
#[derive(Debug)]
pub enum MyError {
    NotFound(u32),
    InvalidInput(String),
    IoError(std::io::Error),
}
```

**Lợi ích:**
- Type-safe: Compiler giúp kiểm tra exhaustive handling
- Self-documenting: Enum variants mô tả các loại lỗi có thể xảy ra
- Pattern matching: Xử lý từng loại lỗi khác nhau

### 5.2 std::error::Error trait
Để error type hoạt động tốt với ecosystem, implement trait `Error`:

```rust
use std::error::Error;
use std::fmt;

impl fmt::Display for MyError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            MyError::NotFound(id) => write!(f, "Item {} not found", id),
            MyError::InvalidInput(msg) => write!(f, "Invalid input: {}", msg),
            MyError::IoError(e) => write!(f, "IO error: {}", e),
        }
    }
}

impl Error for MyError {}
```

### 5.3 From trait - Error Conversion
`From` trait cho phép tự động chuyển đổi error types:

```rust
impl From<std::io::Error> for MyError {
    fn from(error: std::io::Error) -> Self {
        MyError::IoError(error)
    }
}

// Giờ có thể dùng ? với io::Error và tự động convert
fn read_file() -> Result<String, MyError> {
    let content = std::fs::read_to_string("file.txt")?;  // Tự động convert
    Ok(content)
}
```

### 5.4 Type Alias cho Result
```rust
// Định nghĩa type alias
pub type TaskResult<T> = Result<T, TaskError>;

// Sử dụng
fn do_something() -> TaskResult<u32> {
    Ok(42)
}
```

---

## Thực hành từng bước

### Bước 1: Tạo file error.rs

**Tạo file mới:** `src/error.rs`

```rust
use std::error::Error;
use std::fmt;
use std::io;

/// Custom error type cho Task Manager
#[derive(Debug)]
pub enum TaskError {
    /// Task với ID cụ thể không tồn tại
    TaskNotFound(u32),

    /// Tiêu đề task bị rỗng
    EmptyTitle,

    /// Title vượt quá giới hạn ký tự
    TitleTooLong(usize),

    /// ID không hợp lệ (từ input string)
    InvalidId(String),

    /// Priority không hợp lệ
    InvalidPriority(String),

    /// Lỗi đọc/ghi file
    IoError(io::Error),

    /// Lỗi parse/serialize JSON
    JsonError(String),

    /// Dữ liệu trong file bị corrupt
    DataCorruption(String),

    /// Tag không hợp lệ
    InvalidTag(String),

    /// Due date không hợp lệ (trước created_at)
    InvalidDueDate,
}

/// Type alias để code gọn hơn
pub type TaskResult<T> = Result<T, TaskError>;

// Implement Display trait để có thể in lỗi ra
impl fmt::Display for TaskError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            TaskError::TaskNotFound(id) => {
                write!(f, "Task với ID {} không tồn tại", id)
            }
            TaskError::EmptyTitle => {
                write!(f, "Tiêu đề không được để trống")
            }
            TaskError::TitleTooLong(len) => {
                write!(f, "Tiêu đề quá dài ({} ký tự, tối đa 200)", len)
            }
            TaskError::InvalidId(input) => {
                write!(f, "ID không hợp lệ: '{}'", input)
            }
            TaskError::InvalidPriority(input) => {
                write!(f, "Priority không hợp lệ: '{}'. Chọn: low, medium, high, urgent", input)
            }
            TaskError::IoError(e) => {
                write!(f, "Lỗi file I/O: {}", e)
            }
            TaskError::JsonError(msg) => {
                write!(f, "Lỗi JSON: {}", msg)
            }
            TaskError::DataCorruption(details) => {
                write!(f, "File dữ liệu bị lỗi: {}", details)
            }
            TaskError::InvalidTag(msg) => {
                write!(f, "Tag không hợp lệ: {}", msg)
            }
            TaskError::InvalidDueDate => {
                write!(f, "Due date phải sau ngày tạo task")
            }
        }
    }
}

// Implement Error trait
impl Error for TaskError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            TaskError::IoError(e) => Some(e),
            _ => None,
        }
    }
}

// Implement From<io::Error> để tự động convert
impl From<io::Error> for TaskError {
    fn from(error: io::Error) -> Self {
        TaskError::IoError(error)
    }
}

// Implement From<serde_json::Error> để tự động convert
impl From<serde_json::Error> for TaskError {
    fn from(error: serde_json::Error) -> Self {
        TaskError::JsonError(error.to_string())
    }
}
```

**Giải thích chi tiết:**

1. **`#[derive(Debug)]`:** Cho phép in debug với `{:?}`

2. **Enum variants:**
   - `TaskNotFound(u32)`: Chứa ID của task không tìm thấy
   - `IoError(io::Error)`: Wrap std::io::Error
   - Các loại khác tùy context

3. **`impl Display`:** Định dạng error message thân thiện với user

4. **`impl Error`:**
   - `source()`: Trả về underlying error (nếu có)
   - Cho phép chain errors

5. **`impl From<...>`:** Tự động convert từ error types khác

---

### Bước 2: Cập nhật task_manager.rs

**Sửa file:** `src/task_manager.rs`

Thay đổi imports và return types:

```rust
use std::collections::HashMap;
use std::fs;
use std::path::Path;
use crate::task::{Task, Priority};
use crate::error::{TaskError, TaskResult};

// ... struct TaskManager giữ nguyên ...

impl TaskManager {
    // ===== CONSTRUCTORS giữ nguyên =====

    // ===== CREATE - Cập nhật return type =====

    /// Thêm task mới với title và description
    pub fn add_task(&mut self, title: String, description: String) -> TaskResult<u32> {
        // Validate title
        let title = title.trim().to_string();
        if title.is_empty() {
            return Err(TaskError::EmptyTitle);
        }
        if title.len() > 200 {
            return Err(TaskError::TitleTooLong(title.len()));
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
    ) -> TaskResult<u32> {
        let title = title.trim().to_string();
        if title.is_empty() {
            return Err(TaskError::EmptyTitle);
        }
        if title.len() > 200 {
            return Err(TaskError::TitleTooLong(title.len()));
        }

        let id = self.next_id;
        let task = Task::new(id, title, description).with_priority(priority);
        self.tasks.insert(id, task);
        self.next_id += 1;

        Ok(id)
    }

    // ===== READ - Giữ nguyên (trả về Option) =====

    // ===== UPDATE - Cập nhật return type =====

    /// Cập nhật title và/hoặc description của task
    pub fn update_task(
        &mut self,
        id: u32,
        title: Option<String>,
        description: Option<String>,
    ) -> TaskResult<()> {
        let task = self.tasks.get_mut(&id)
            .ok_or(TaskError::TaskNotFound(id))?;

        if let Some(new_title) = title {
            let new_title = new_title.trim().to_string();
            if new_title.is_empty() {
                return Err(TaskError::EmptyTitle);
            }
            if new_title.len() > 200 {
                return Err(TaskError::TitleTooLong(new_title.len()));
            }
            task.title = new_title;
        }

        if let Some(new_desc) = description {
            task.description = new_desc;
        }

        Ok(())
    }

    /// Đặt priority cho task
    pub fn set_priority(&mut self, id: u32, priority: Priority) -> TaskResult<()> {
        let task = self.tasks.get_mut(&id)
            .ok_or(TaskError::TaskNotFound(id))?;

        task.priority = priority;
        Ok(())
    }

    /// Toggle trạng thái completed
    pub fn toggle_complete(&mut self, id: u32) -> TaskResult<bool> {
        let task = self.tasks.get_mut(&id)
            .ok_or(TaskError::TaskNotFound(id))?;

        task.completed = !task.completed;
        Ok(task.completed)
    }

    /// Đánh dấu task là completed
    pub fn complete_task(&mut self, id: u32) -> TaskResult<()> {
        let task = self.tasks.get_mut(&id)
            .ok_or(TaskError::TaskNotFound(id))?;

        task.completed = true;
        Ok(())
    }

    /// Đánh dấu task là chưa completed
    pub fn uncomplete_task(&mut self, id: u32) -> TaskResult<()> {
        let task = self.tasks.get_mut(&id)
            .ok_or(TaskError::TaskNotFound(id))?;

        task.completed = false;
        Ok(())
    }

    /// Thêm tag vào task
    pub fn add_tag(&mut self, id: u32, tag: String) -> TaskResult<()> {
        // Validate tag
        let tag = tag.trim().to_string();
        if tag.is_empty() {
            return Err(TaskError::InvalidTag("Tag không được để trống".into()));
        }
        if tag.len() > 50 {
            return Err(TaskError::InvalidTag("Tag tối đa 50 ký tự".into()));
        }

        let task = self.tasks.get_mut(&id)
            .ok_or(TaskError::TaskNotFound(id))?;

        task.add_tag(tag);
        Ok(())
    }

    /// Xóa tag khỏi task
    pub fn remove_tag(&mut self, id: u32, tag: &str) -> TaskResult<()> {
        let task = self.tasks.get_mut(&id)
            .ok_or(TaskError::TaskNotFound(id))?;

        task.remove_tag(tag);
        Ok(())
    }

    // ===== DELETE =====

    /// Xóa task theo ID
    pub fn delete_task(&mut self, id: u32) -> TaskResult<Task> {
        self.tasks.remove(&id)
            .ok_or(TaskError::TaskNotFound(id))
    }

    // ===== FILE I/O =====

    /// Lưu tất cả tasks vào file JSON
    pub fn save_to_file(&self) -> TaskResult<()> {
        let tasks_vec: Vec<&Task> = self.tasks.values().collect();

        let json = serde_json::to_string_pretty(&tasks_vec)?;  // Auto-convert với From

        fs::write(&self.data_file, json)?;  // Auto-convert với From

        Ok(())
    }

    /// Lưu vào file với đường dẫn tùy chỉnh
    pub fn save_to_path(&self, path: &str) -> TaskResult<()> {
        let tasks_vec: Vec<&Task> = self.tasks.values().collect();

        let json = serde_json::to_string_pretty(&tasks_vec)?;

        fs::write(path, json)?;

        Ok(())
    }

    /// Đọc tasks từ file JSON
    pub fn load_from_file(data_file: String) -> TaskResult<Self> {
        let path = Path::new(&data_file);

        if !path.exists() {
            return Ok(TaskManager::with_file(data_file));
        }

        let json = fs::read_to_string(&data_file)?;

        if json.trim().is_empty() {
            return Ok(TaskManager::with_file(data_file));
        }

        let tasks_vec: Vec<Task> = serde_json::from_str(&json)
            .map_err(|e| TaskError::DataCorruption(e.to_string()))?;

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

    /// Tải lại dữ liệu từ file
    pub fn reload(&mut self) -> TaskResult<()> {
        let loaded = TaskManager::load_from_file(self.data_file.clone())?;
        self.tasks = loaded.tasks;
        self.next_id = loaded.next_id;
        Ok(())
    }

    // ===== AUTO-SAVE WRAPPERS =====

    pub fn add_task_and_save(&mut self, title: String, description: String) -> TaskResult<u32> {
        let id = self.add_task(title, description)?;
        self.save_to_file()?;
        Ok(id)
    }

    pub fn add_task_with_priority_and_save(
        &mut self,
        title: String,
        description: String,
        priority: Priority,
    ) -> TaskResult<u32> {
        let id = self.add_task_with_priority(title, description, priority)?;
        self.save_to_file()?;
        Ok(id)
    }

    pub fn update_task_and_save(
        &mut self,
        id: u32,
        title: Option<String>,
        description: Option<String>,
    ) -> TaskResult<()> {
        self.update_task(id, title, description)?;
        self.save_to_file()?;
        Ok(())
    }

    pub fn toggle_complete_and_save(&mut self, id: u32) -> TaskResult<bool> {
        let status = self.toggle_complete(id)?;
        self.save_to_file()?;
        Ok(status)
    }

    pub fn delete_task_and_save(&mut self, id: u32) -> TaskResult<Task> {
        let task = self.delete_task(id)?;
        self.save_to_file()?;
        Ok(task)
    }

    pub fn set_priority_and_save(&mut self, id: u32, priority: Priority) -> TaskResult<()> {
        self.set_priority(id, priority)?;
        self.save_to_file()?;
        Ok(())
    }

    pub fn add_tag_and_save(&mut self, id: u32, tag: String) -> TaskResult<()> {
        self.add_tag(id, tag)?;
        self.save_to_file()?;
        Ok(())
    }

    pub fn remove_tag_and_save(&mut self, id: u32, tag: &str) -> TaskResult<()> {
        self.remove_tag(id, tag)?;
        self.save_to_file()?;
        Ok(())
    }

    // ===== QUERY methods giữ nguyên =====
}
```

**Điểm khác biệt chính:**

1. **Return type:** `Result<T, String>` → `TaskResult<T>`

2. **Error creation:**
   ```rust
   // Trước
   Err(String::from("Task không tồn tại"))

   // Sau
   Err(TaskError::TaskNotFound(id))
   ```

3. **Error conversion tự động:**
   ```rust
   // Trước
   fs::write(...).map_err(|e| format!("Lỗi: {}", e))?;

   // Sau - nhờ From trait
   fs::write(...)?;
   ```

---

### Bước 3: Cập nhật main.rs

**Sửa file:** `src/main.rs`

Thêm module error và cập nhật error handling:

```rust
mod task;
mod task_manager;
mod cli;
mod display;
mod interactive;
mod error;  // Thêm module error

use clap::Parser;
use cli::{Cli, Commands};
use task::Priority;
use task_manager::TaskManager;
use error::TaskError;  // Import TaskError

fn main() {
    let cli = Cli::parse();

    // Load TaskManager với error handling cải tiến
    let mut manager = match TaskManager::load_from_file("tasks.json".into()) {
        Ok(m) => m,
        Err(e) => {
            // Xử lý từng loại error khác nhau
            match &e {
                TaskError::DataCorruption(details) => {
                    display::print_error(&format!("File dữ liệu bị lỗi: {}", details));
                    display::print_info("Bạn có thể:");
                    display::print_info("  1. Xóa file tasks.json để bắt đầu lại");
                    display::print_info("  2. Sửa file JSON thủ công");
                    return;
                }
                TaskError::IoError(io_err) => {
                    display::print_error(&format!("Lỗi đọc file: {}", io_err));
                    display::print_info("Tạo TaskManager mới...");
                    TaskManager::new()
                }
                _ => {
                    display::print_error(&e.to_string());
                    TaskManager::new()
                }
            }
        }
    };

    match cli.command {
        None => interactive::run(&mut manager),
        Some(cmd) => handle_command(&mut manager, cmd),
    }
}

fn handle_command(manager: &mut TaskManager, command: Commands) {
    // Sử dụng helper function để xử lý errors
    if let Err(e) = execute_command(manager, command) {
        handle_error(e);
    }
}

/// Thực thi command và trả về Result
fn execute_command(manager: &mut TaskManager, command: Commands) -> Result<(), TaskError> {
    match command {
        Commands::Add { title, description, priority, tags } => {
            let priority = Priority::from_str(&priority)
                .ok_or_else(|| TaskError::InvalidPriority(priority.clone()))?;

            let id = manager.add_task_with_priority(title.clone(), description, priority)?;

            for tag in tags {
                manager.add_tag(id, tag)?;
            }

            manager.save_to_file()?;
            display::print_success(&format!("Đã tạo task '{}' với ID: {}", title, id));
        }

        Commands::List { pending, completed, priority, tag } => {
            let mut tasks = manager.get_all_tasks_sorted();

            if pending {
                tasks = tasks.into_iter().filter(|t| !t.completed).collect();
            } else if completed {
                tasks = tasks.into_iter().filter(|t| t.completed).collect();
            }

            if let Some(p) = priority {
                let priority = Priority::from_str(&p)
                    .ok_or_else(|| TaskError::InvalidPriority(p))?;
                tasks = tasks.into_iter().filter(|t| t.priority == priority).collect();
            }

            if let Some(t) = tag {
                tasks = tasks.into_iter().filter(|task| task.has_tag(&t)).collect();
            }

            display::print_task_list(&tasks, false);
        }

        Commands::Complete { id } => {
            let status = manager.toggle_complete_and_save(id)?;
            if status {
                display::print_success(&format!("Đã đánh dấu task {} hoàn thành!", id));
            } else {
                display::print_success(&format!("Đã bỏ đánh dấu hoàn thành cho task {}!", id));
            }
        }

        Commands::Delete { id } => {
            let task = manager.delete_task_and_save(id)?;
            display::print_success(&format!("Đã xóa task: {}", task.title));
        }

        Commands::Update { id, title, description, priority } => {
            if title.is_some() || description.is_some() {
                manager.update_task(id, title, description)?;
            }

            if let Some(p) = priority {
                let priority = Priority::from_str(&p)
                    .ok_or_else(|| TaskError::InvalidPriority(p))?;
                manager.set_priority(id, priority)?;
            }

            manager.save_to_file()?;
            display::print_success(&format!("Đã cập nhật task {}!", id));
        }

        Commands::Priority { id, priority } => {
            let p = Priority::from_str(&priority)
                .ok_or_else(|| TaskError::InvalidPriority(priority.clone()))?;
            manager.set_priority_and_save(id, p)?;
            display::print_success(&format!("Đã đặt priority {} cho task {}!", priority, id));
        }

        Commands::Tag { id, tag } => {
            manager.add_tag_and_save(id, tag.clone())?;
            display::print_success(&format!("Đã thêm tag '{}' vào task {}!", tag, id));
        }

        Commands::Search { query } => {
            let query_lower = query.to_lowercase();
            let results: Vec<&task::Task> = manager
                .get_all_tasks()
                .into_iter()
                .filter(|task| {
                    task.title.to_lowercase().contains(&query_lower)
                        || task.description.to_lowercase().contains(&query_lower)
                })
                .collect();

            if results.is_empty() {
                display::print_info(&format!("Không tìm thấy task với từ khóa '{}'", query));
            } else {
                println!("Kết quả tìm kiếm cho '{}':", query);
                display::print_task_list(&results, false);
            }
        }

        Commands::Overdue => {
            let overdue = manager.get_overdue_tasks();
            if overdue.is_empty() {
                display::print_success("Không có task nào quá hạn!");
            } else {
                println!("⚠️ TASKS QUÁ HẠN:");
                display::print_task_list(&overdue, true);
            }
        }

        Commands::Stats => {
            print_stats(manager);
        }
    }

    Ok(())
}

/// Xử lý và hiển thị error
fn handle_error(error: TaskError) {
    match error {
        TaskError::TaskNotFound(id) => {
            display::print_error(&format!("Task với ID {} không tồn tại", id));
            display::print_info("Dùng 'todo list' để xem danh sách tasks");
        }
        TaskError::EmptyTitle => {
            display::print_error("Tiêu đề không được để trống");
        }
        TaskError::TitleTooLong(len) => {
            display::print_error(&format!("Tiêu đề quá dài ({} ký tự)", len));
            display::print_info("Tiêu đề tối đa 200 ký tự");
        }
        TaskError::InvalidPriority(p) => {
            display::print_error(&format!("Priority '{}' không hợp lệ", p));
            display::print_info("Chọn: low, medium, high, urgent");
        }
        TaskError::InvalidTag(msg) => {
            display::print_error(&format!("Tag không hợp lệ: {}", msg));
        }
        TaskError::IoError(e) => {
            display::print_error(&format!("Lỗi file: {}", e));
        }
        TaskError::JsonError(msg) => {
            display::print_error(&format!("Lỗi dữ liệu JSON: {}", msg));
        }
        TaskError::DataCorruption(details) => {
            display::print_error(&format!("File dữ liệu bị lỗi: {}", details));
        }
        _ => {
            display::print_error(&error.to_string());
        }
    }
}

/// Hiển thị thống kê
fn print_stats(manager: &TaskManager) {
    let all = manager.get_all_tasks();
    let completed = manager.get_completed_tasks();
    let pending = manager.get_pending_tasks();
    let overdue = manager.get_overdue_tasks();

    let total = all.len();
    let completion_rate = if total > 0 {
        (completed.len() as f64 / total as f64) * 100.0
    } else {
        0.0
    };

    display::print_header("THỐNG KÊ");
    println!("Tổng số tasks:    {}", total);
    println!("Đã hoàn thành:    {} ({:.1}%)", completed.len(), completion_rate);
    println!("Chưa hoàn thành:  {}", pending.len());
    println!("Quá hạn:          {}", overdue.len());

    println!("\nTheo Priority:");
    println!("  🔴 Urgent: {}", manager.get_tasks_by_priority(Priority::Urgent).len());
    println!("  🟠 High:   {}", manager.get_tasks_by_priority(Priority::High).len());
    println!("  🟡 Medium: {}", manager.get_tasks_by_priority(Priority::Medium).len());
    println!("  🟢 Low:    {}", manager.get_tasks_by_priority(Priority::Low).len());
}
```

---

### Bước 4: Cập nhật interactive.rs

**Sửa file:** `src/interactive.rs`

Cập nhật để sử dụng TaskError:

```rust
use std::io::{self, Write};
use crate::task::Priority;
use crate::task_manager::TaskManager;
use crate::display;
use crate::error::TaskError;

// ... phần đầu giữ nguyên ...

/// Thêm task mới
fn add_task(manager: &mut TaskManager) {
    display::print_header("THÊM TASK MỚI");

    let title = read_input("Tiêu đề: ");
    if title.is_empty() {
        display::print_error("Tiêu đề không được để trống!");
        return;
    }

    let description = read_input("Mô tả (Enter để bỏ qua): ");

    println!("\nChọn priority:");
    println!("  1. 🟢 Low");
    println!("  2. 🟡 Medium (mặc định)");
    println!("  3. 🟠 High");
    println!("  4. 🔴 Urgent");

    let priority_input = read_input("Priority (1-4): ");
    let priority = match priority_input.as_str() {
        "1" => Priority::Low,
        "3" => Priority::High,
        "4" => Priority::Urgent,
        _ => Priority::Medium,
    };

    let tags_input = read_input("Tags (phân cách bằng dấu phẩy, Enter để bỏ qua): ");
    let tags: Vec<String> = if tags_input.is_empty() {
        vec![]
    } else {
        tags_input
            .split(',')
            .map(|s| s.trim().to_string())
            .filter(|s| !s.is_empty())
            .collect()
    };

    match manager.add_task_with_priority(title.clone(), description, priority) {
        Ok(id) => {
            for tag in tags {
                if let Err(e) = manager.add_tag(id, tag) {
                    display::print_error(&format!("Lỗi thêm tag: {}", e));
                }
            }

            if let Err(e) = manager.save_to_file() {
                display::print_error(&format!("Lỗi lưu file: {}", e));
            }

            display::print_success(&format!("Đã tạo task '{}' với ID: {}", title, id));
        }
        Err(e) => handle_task_error(e),
    }
}

/// Xử lý error trong interactive mode
fn handle_task_error(error: TaskError) {
    match error {
        TaskError::TaskNotFound(id) => {
            display::print_error(&format!("Task {} không tồn tại!", id));
        }
        TaskError::EmptyTitle => {
            display::print_error("Tiêu đề không được để trống!");
        }
        TaskError::TitleTooLong(len) => {
            display::print_error(&format!("Tiêu đề quá dài ({}/200 ký tự)!", len));
        }
        TaskError::InvalidTag(msg) => {
            display::print_error(&format!("Tag không hợp lệ: {}", msg));
        }
        TaskError::IoError(e) => {
            display::print_error(&format!("Lỗi file: {}", e));
        }
        _ => {
            display::print_error(&error.to_string());
        }
    }
}

// ... cập nhật các functions khác tương tự ...
```

---

### Bước 5: Chạy thử

```bash
cargo build
cargo run

# Test các error cases
cargo run -- add -t ""  # Empty title
cargo run -- complete 999  # Task not found
cargo run -- priority 1 invalid  # Invalid priority
```

---

## Cấu trúc thư mục sau Module 5

```
todo/
├── Cargo.toml
├── tasks.json
├── src/
│   ├── main.rs
│   ├── task.rs
│   ├── task_manager.rs
│   ├── cli.rs
│   ├── display.rs
│   ├── interactive.rs
│   └── error.rs        # NEW: Custom error types
```

---

## So sánh trước và sau

### Trước (Module 1-4)
```rust
// Return type
fn add_task(&mut self, title: String) -> Result<u32, String>

// Error handling
Err(String::from("Task không tồn tại"))

// Caller
match manager.add_task(title) {
    Ok(id) => println!("Created: {}", id),
    Err(msg) => println!("Error: {}", msg),  // Không biết loại error
}
```

### Sau (Module 5)
```rust
// Return type
fn add_task(&mut self, title: String) -> TaskResult<u32>

// Error handling
Err(TaskError::EmptyTitle)

// Caller - có thể xử lý từng loại error
match manager.add_task(title) {
    Ok(id) => println!("Created: {}", id),
    Err(TaskError::EmptyTitle) => println!("Title required!"),
    Err(TaskError::TitleTooLong(len)) => println!("Too long: {}", len),
    Err(e) => println!("Error: {}", e),
}
```

---

## Bài tập tự thực hành

1. Thêm error variant `DuplicateTag` khi thêm tag đã tồn tại
2. Implement `std::fmt::Debug` cho TaskError với format đẹp hơn
3. Tạo helper macro `task_err!()` để tạo error nhanh
4. Thêm error codes (ví dụ: E001, E002) cho từng loại error

---

## Tổng kết Module 5

Bạn đã học được:
- Tạo **custom error types** với enum
- Implement `Display` và `Error` traits
- Sử dụng `From` trait để auto-convert errors
- **Type alias** `TaskResult<T>` cho code gọn gàng
- Pattern matching trên error types để xử lý khác nhau
- Tổ chức error handling theo best practices của Rust

**Lợi ích:**
- Code dễ đọc và maintain hơn
- Compiler giúp đảm bảo xử lý đầy đủ các loại lỗi
- Error messages nhất quán và thân thiện với user
- Dễ dàng thêm loại error mới

**Tiếp theo:** Module 6 - Filter & Search để lọc và tìm kiếm tasks nâng cao
