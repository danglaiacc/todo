# Module 4: CLI Interface

## Mục tiêu
Xây dựng giao diện command-line cho phép người dùng tương tác với ứng dụng thông qua các lệnh và Interactive mode.

## Điều kiện tiên quyết
- Hoàn thành Module 1, 2, 3

## Kiến thức Rust cần nắm

### 4.1 Clap - Command Line Argument Parser
**Clap** là thư viện phổ biến nhất để parse command line arguments trong Rust.

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "myapp")]
#[command(about = "Mô tả ứng dụng")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Add { name: String },
    List,
    Delete { id: u32 },
}
```

### 4.2 std::io - Input/Output
```rust
use std::io::{self, Write};

// Đọc input từ user
let mut input = String::new();
io::stdin().read_line(&mut input)?;
let input = input.trim();  // Bỏ newline

// In ra stdout với flush (đảm bảo hiển thị ngay)
print!("Nhập: ");
io::stdout().flush()?;
```

### 4.3 loop và break
```rust
loop {
    // Vòng lặp vô tận
    if condition {
        break;  // Thoát vòng lặp
    }
    continue;  // Bỏ qua phần còn lại, lặp tiếp
}
```

### 4.4 String parsing
```rust
// Parse string thành số
let num: u32 = "42".parse().unwrap();

// Với error handling
match input.parse::<u32>() {
    Ok(n) => println!("Số: {}", n),
    Err(_) => println!("Không phải số!"),
}
```

---

## Thực hành từng bước

### Bước 1: Thêm dependency clap

**Sửa file:** `Cargo.toml`

```toml
[package]
name = "todo"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
chrono = { version = "0.4", features = ["serde"] }
clap = { version = "4.4", features = ["derive"] }
```

**Giải thích:**
- `clap = { version = "4.4", features = ["derive"] }`: Thư viện CLI với derive macros

---

### Bước 2: Tạo file cli.rs

**Tạo file mới:** `src/cli.rs`

```rust
use clap::{Parser, Subcommand};

/// Task Manager CLI - Ứng dụng quản lý công việc
#[derive(Parser)]
#[command(name = "todo")]
#[command(author = "Your Name")]
#[command(version = "1.0")]
#[command(about = "Ứng dụng quản lý công việc trên command line", long_about = None)]
pub struct Cli {
    #[command(subcommand)]
    pub command: Option<Commands>,
}

#[derive(Subcommand)]
pub enum Commands {
    /// Thêm task mới
    Add {
        /// Tiêu đề task (bắt buộc)
        #[arg(short, long)]
        title: String,

        /// Mô tả chi tiết
        #[arg(short, long, default_value = "")]
        description: String,

        /// Mức độ ưu tiên: low, medium, high, urgent
        #[arg(short, long, default_value = "medium")]
        priority: String,

        /// Tags (có thể nhiều)
        #[arg(short = 'g', long = "tag")]
        tags: Vec<String>,
    },

    /// Hiển thị danh sách tasks
    List {
        /// Chỉ hiện tasks chưa hoàn thành
        #[arg(short, long)]
        pending: bool,

        /// Chỉ hiện tasks đã hoàn thành
        #[arg(short, long)]
        completed: bool,

        /// Lọc theo priority: low, medium, high, urgent
        #[arg(long)]
        priority: Option<String>,

        /// Lọc theo tag
        #[arg(short = 'g', long = "tag")]
        tag: Option<String>,
    },

    /// Đánh dấu task hoàn thành
    Complete {
        /// ID của task
        id: u32,
    },

    /// Xóa task
    Delete {
        /// ID của task cần xóa
        id: u32,
    },

    /// Cập nhật task
    Update {
        /// ID của task cần cập nhật
        id: u32,

        /// Tiêu đề mới
        #[arg(short, long)]
        title: Option<String>,

        /// Mô tả mới
        #[arg(short, long)]
        description: Option<String>,

        /// Priority mới
        #[arg(short, long)]
        priority: Option<String>,
    },

    /// Đặt priority cho task
    Priority {
        /// ID của task
        id: u32,

        /// Priority mới: low, medium, high, urgent
        priority: String,
    },

    /// Thêm tag vào task
    Tag {
        /// ID của task
        id: u32,

        /// Tag cần thêm
        tag: String,
    },

    /// Tìm kiếm tasks
    Search {
        /// Từ khóa tìm kiếm
        query: String,
    },

    /// Hiển thị tasks quá hạn
    Overdue,

    /// Hiển thị thống kê
    Stats,
}
```

**Giải thích chi tiết:**

1. **`#[derive(Parser)]`:** Derive macro để tự động implement CLI parsing

2. **`#[command(...)]`:** Attributes cho command:
   - `name`: Tên chương trình
   - `about`: Mô tả ngắn
   - `version`: Phiên bản

3. **`#[command(subcommand)]`:** Đánh dấu field chứa subcommands

4. **`#[arg(...)]`:** Attributes cho argument:
   - `short`: Flag ngắn (-t)
   - `long`: Flag dài (--title)
   - `default_value`: Giá trị mặc định
   - `Option<String>`: Argument không bắt buộc

5. **`Option<Commands>`:** Cho phép chạy không có subcommand (sẽ vào interactive mode)

---

### Bước 3: Tạo module display để hiển thị đẹp

**Tạo file mới:** `src/display.rs`

```rust
use crate::task::Task;

/// Hiển thị một task
pub fn print_task(task: &Task) {
    println!(
        "{} {} [{}] {}{}",
        task.status_emoji(),
        task.priority.emoji(),
        task.id,
        task.title,
        if task.is_overdue() { " ⚠️ OVERDUE" } else { "" }
    );

    // Hiển thị description nếu có
    if !task.description.is_empty() {
        println!("   📝 {}", task.description);
    }

    // Hiển thị tags nếu có
    if !task.tags.is_empty() {
        println!("   🏷️  {}", task.tags.join(", "));
    }

    // Hiển thị due date nếu có
    if let Some(due) = &task.due_date {
        println!("   📅 Due: {}", due.format("%Y-%m-%d %H:%M"));
    }

    // Hiển thị created date
    println!("   🕐 Created: {}", task.created_at.format("%Y-%m-%d %H:%M"));
}

/// Hiển thị task ngắn gọn (compact)
pub fn print_task_compact(task: &Task) {
    println!(
        "{} {} [{}] {}{}",
        task.status_emoji(),
        task.priority.emoji(),
        task.id,
        task.title,
        if task.is_overdue() { " ⚠️" } else { "" }
    );
}

/// Hiển thị danh sách tasks
pub fn print_task_list(tasks: &[&Task], show_details: bool) {
    if tasks.is_empty() {
        println!("📭 Không có task nào.");
        return;
    }

    println!("━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━");
    for task in tasks {
        if show_details {
            print_task(task);
            println!("─────────────────────────────────────────");
        } else {
            print_task_compact(task);
        }
    }
    println!("━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━");
    println!("Tổng: {} task(s)", tasks.len());
}

/// Hiển thị message thành công
pub fn print_success(message: &str) {
    println!("✅ {}", message);
}

/// Hiển thị message lỗi
pub fn print_error(message: &str) {
    println!("❌ {}", message);
}

/// Hiển thị message info
pub fn print_info(message: &str) {
    println!("ℹ️  {}", message);
}

/// Hiển thị header
pub fn print_header(title: &str) {
    println!("\n╔════════════════════════════════════════╗");
    println!("║  {:^36}  ║", title);
    println!("╚════════════════════════════════════════╝\n");
}
```

---

### Bước 4: Tạo module interactive cho Interactive Mode

**Tạo file mới:** `src/interactive.rs`

```rust
use std::io::{self, Write};
use crate::task::Priority;
use crate::task_manager::TaskManager;
use crate::display;

/// Chạy interactive mode
pub fn run(manager: &mut TaskManager) {
    display::print_header("TASK MANAGER");

    loop {
        print_menu();

        let choice = read_input("Chọn chức năng (1-7): ");

        match choice.as_str() {
            "1" => add_task(manager),
            "2" => list_tasks(manager),
            "3" => complete_task(manager),
            "4" => edit_task(manager),
            "5" => delete_task(manager),
            "6" => search_tasks(manager),
            "7" | "q" | "Q" => {
                // Lưu trước khi thoát
                match manager.save_to_file() {
                    Ok(_) => display::print_success("Đã lưu dữ liệu. Tạm biệt!"),
                    Err(e) => display::print_error(&format!("Lỗi lưu file: {}", e)),
                }
                break;
            }
            _ => display::print_error("Lựa chọn không hợp lệ!"),
        }

        println!();  // Dòng trống giữa các thao tác
    }
}

/// Hiển thị menu
fn print_menu() {
    println!("┌─────────────────────────────────────────┐");
    println!("│  1. ➕ Thêm task mới                    │");
    println!("│  2. 📋 Xem danh sách tasks              │");
    println!("│  3. ✅ Đánh dấu hoàn thành              │");
    println!("│  4. ✏️  Sửa task                        │");
    println!("│  5. 🗑️  Xóa task                        │");
    println!("│  6. 🔍 Tìm kiếm                         │");
    println!("│  7. 🚪 Thoát (và lưu)                   │");
    println!("└─────────────────────────────────────────┘");
}

/// Đọc input từ user
fn read_input(prompt: &str) -> String {
    print!("{}", prompt);
    io::stdout().flush().unwrap();

    let mut input = String::new();
    io::stdin().read_line(&mut input).unwrap();
    input.trim().to_string()
}

/// Đọc input, trả về None nếu user nhập trống
fn read_input_optional(prompt: &str) -> Option<String> {
    let input = read_input(prompt);
    if input.is_empty() {
        None
    } else {
        Some(input)
    }
}

/// Thêm task mới
fn add_task(manager: &mut TaskManager) {
    display::print_header("THÊM TASK MỚI");

    let title = read_input("Tiêu đề: ");
    if title.is_empty() {
        display::print_error("Tiêu đề không được để trống!");
        return;
    }

    let description = read_input("Mô tả (Enter để bỏ qua): ");

    // Chọn priority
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
        _ => Priority::Medium,  // Default
    };

    // Thêm tags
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

    // Tạo task
    match manager.add_task_with_priority(title.clone(), description, priority) {
        Ok(id) => {
            // Thêm tags
            for tag in tags {
                let _ = manager.add_tag(id, tag);
            }

            // Lưu file
            if let Err(e) = manager.save_to_file() {
                display::print_error(&format!("Lỗi lưu file: {}", e));
            }

            display::print_success(&format!("Đã tạo task '{}' với ID: {}", title, id));
        }
        Err(e) => display::print_error(&e),
    }
}

/// Hiển thị danh sách tasks
fn list_tasks(manager: &TaskManager) {
    display::print_header("DANH SÁCH TASKS");

    println!("Lọc theo:");
    println!("  1. Tất cả");
    println!("  2. Chưa hoàn thành");
    println!("  3. Đã hoàn thành");
    println!("  4. Tasks quá hạn");

    let filter = read_input("Chọn (1-4): ");

    let tasks: Vec<&crate::task::Task> = match filter.as_str() {
        "2" => manager.get_pending_tasks(),
        "3" => manager.get_completed_tasks(),
        "4" => manager.get_overdue_tasks(),
        _ => manager.get_all_tasks_sorted(),
    };

    display::print_task_list(&tasks, false);
}

/// Đánh dấu task hoàn thành
fn complete_task(manager: &mut TaskManager) {
    display::print_header("ĐÁNH DẤU HOÀN THÀNH");

    // Hiển thị tasks chưa hoàn thành
    let pending = manager.get_pending_tasks();
    if pending.is_empty() {
        display::print_info("Không có task nào cần hoàn thành!");
        return;
    }

    println!("Tasks chưa hoàn thành:");
    display::print_task_list(&pending, false);

    let id_input = read_input("\nNhập ID task: ");
    match id_input.parse::<u32>() {
        Ok(id) => {
            match manager.toggle_complete_and_save(id) {
                Ok(status) => {
                    if status {
                        display::print_success(&format!("Đã đánh dấu task {} là hoàn thành!", id));
                    } else {
                        display::print_success(&format!("Đã bỏ đánh dấu hoàn thành cho task {}!", id));
                    }
                }
                Err(e) => display::print_error(&e),
            }
        }
        Err(_) => display::print_error("ID không hợp lệ!"),
    }
}

/// Sửa task
fn edit_task(manager: &mut TaskManager) {
    display::print_header("SỬA TASK");

    // Hiển thị tất cả tasks
    let tasks = manager.get_all_tasks_sorted();
    if tasks.is_empty() {
        display::print_info("Không có task nào!");
        return;
    }

    display::print_task_list(&tasks, false);

    let id_input = read_input("\nNhập ID task cần sửa: ");
    let id: u32 = match id_input.parse() {
        Ok(n) => n,
        Err(_) => {
            display::print_error("ID không hợp lệ!");
            return;
        }
    };

    // Kiểm tra task tồn tại
    if manager.get_task(id).is_none() {
        display::print_error(&format!("Task với ID {} không tồn tại!", id));
        return;
    }

    println!("\nChọn thông tin cần sửa:");
    println!("  1. Tiêu đề");
    println!("  2. Mô tả");
    println!("  3. Priority");
    println!("  4. Cả tiêu đề và mô tả");

    let choice = read_input("Chọn (1-4): ");

    match choice.as_str() {
        "1" => {
            let new_title = read_input("Tiêu đề mới: ");
            match manager.update_task_and_save(id, Some(new_title), None) {
                Ok(_) => display::print_success("Đã cập nhật tiêu đề!"),
                Err(e) => display::print_error(&e),
            }
        }
        "2" => {
            let new_desc = read_input("Mô tả mới: ");
            match manager.update_task_and_save(id, None, Some(new_desc)) {
                Ok(_) => display::print_success("Đã cập nhật mô tả!"),
                Err(e) => display::print_error(&e),
            }
        }
        "3" => {
            println!("Chọn priority mới:");
            println!("  1. 🟢 Low");
            println!("  2. 🟡 Medium");
            println!("  3. 🟠 High");
            println!("  4. 🔴 Urgent");

            let p_input = read_input("Priority (1-4): ");
            let priority = match p_input.as_str() {
                "1" => Priority::Low,
                "2" => Priority::Medium,
                "3" => Priority::High,
                "4" => Priority::Urgent,
                _ => {
                    display::print_error("Lựa chọn không hợp lệ!");
                    return;
                }
            };

            match manager.set_priority_and_save(id, priority) {
                Ok(_) => display::print_success("Đã cập nhật priority!"),
                Err(e) => display::print_error(&e),
            }
        }
        "4" => {
            let new_title = read_input_optional("Tiêu đề mới (Enter để giữ nguyên): ");
            let new_desc = read_input_optional("Mô tả mới (Enter để giữ nguyên): ");

            match manager.update_task_and_save(id, new_title, new_desc) {
                Ok(_) => display::print_success("Đã cập nhật task!"),
                Err(e) => display::print_error(&e),
            }
        }
        _ => display::print_error("Lựa chọn không hợp lệ!"),
    }
}

/// Xóa task
fn delete_task(manager: &mut TaskManager) {
    display::print_header("XÓA TASK");

    let tasks = manager.get_all_tasks_sorted();
    if tasks.is_empty() {
        display::print_info("Không có task nào!");
        return;
    }

    display::print_task_list(&tasks, false);

    let id_input = read_input("\nNhập ID task cần xóa: ");
    let id: u32 = match id_input.parse() {
        Ok(n) => n,
        Err(_) => {
            display::print_error("ID không hợp lệ!");
            return;
        }
    };

    // Xác nhận
    let confirm = read_input(&format!("Bạn có chắc muốn xóa task {} không? (y/N): ", id));
    if confirm.to_lowercase() != "y" {
        display::print_info("Đã hủy xóa.");
        return;
    }

    match manager.delete_task_and_save(id) {
        Ok(task) => display::print_success(&format!("Đã xóa task: {}", task.title)),
        Err(e) => display::print_error(&e),
    }
}

/// Tìm kiếm tasks
fn search_tasks(manager: &TaskManager) {
    display::print_header("TÌM KIẾM");

    let query = read_input("Nhập từ khóa: ");
    if query.is_empty() {
        display::print_error("Từ khóa không được để trống!");
        return;
    }

    let query_lower = query.to_lowercase();

    let results: Vec<&crate::task::Task> = manager
        .get_all_tasks()
        .into_iter()
        .filter(|task| {
            task.title.to_lowercase().contains(&query_lower)
                || task.description.to_lowercase().contains(&query_lower)
                || task.tags.iter().any(|t| t.to_lowercase().contains(&query_lower))
        })
        .collect();

    if results.is_empty() {
        display::print_info(&format!("Không tìm thấy task nào với từ khóa '{}'", query));
    } else {
        println!("Kết quả tìm kiếm cho '{}':", query);
        display::print_task_list(&results, true);
    }
}
```

---

### Bước 5: Cập nhật main.rs

**Sửa file:** `src/main.rs`

```rust
mod task;
mod task_manager;
mod cli;
mod display;
mod interactive;

use clap::Parser;
use cli::{Cli, Commands};
use task::Priority;
use task_manager::TaskManager;

fn main() {
    // Parse command line arguments
    let cli = Cli::parse();

    // Load TaskManager từ file
    let mut manager = match TaskManager::load_from_file("tasks.json".into()) {
        Ok(m) => m,
        Err(e) => {
            display::print_error(&format!("Lỗi load dữ liệu: {}", e));
            display::print_info("Tạo TaskManager mới...");
            TaskManager::new()
        }
    };

    // Xử lý commands
    match cli.command {
        // Không có command -> Interactive mode
        None => {
            interactive::run(&mut manager);
        }

        Some(cmd) => {
            handle_command(&mut manager, cmd);
        }
    }
}

/// Xử lý các commands
fn handle_command(manager: &mut TaskManager, command: Commands) {
    match command {
        // ADD
        Commands::Add { title, description, priority, tags } => {
            let priority = Priority::from_str(&priority).unwrap_or(Priority::Medium);

            match manager.add_task_with_priority(title.clone(), description, priority) {
                Ok(id) => {
                    // Thêm tags
                    for tag in tags {
                        let _ = manager.add_tag(id, tag);
                    }

                    // Save
                    if let Err(e) = manager.save_to_file() {
                        display::print_error(&format!("Lỗi lưu file: {}", e));
                    } else {
                        display::print_success(&format!("Đã tạo task '{}' với ID: {}", title, id));
                    }
                }
                Err(e) => display::print_error(&e),
            }
        }

        // LIST
        Commands::List { pending, completed, priority, tag } => {
            let mut tasks = manager.get_all_tasks_sorted();

            // Apply filters
            if pending {
                tasks = tasks.into_iter().filter(|t| !t.completed).collect();
            } else if completed {
                tasks = tasks.into_iter().filter(|t| t.completed).collect();
            }

            if let Some(p) = priority {
                if let Some(priority) = Priority::from_str(&p) {
                    tasks = tasks.into_iter().filter(|t| t.priority == priority).collect();
                }
            }

            if let Some(t) = tag {
                tasks = tasks.into_iter().filter(|task| task.has_tag(&t)).collect();
            }

            display::print_task_list(&tasks, false);
        }

        // COMPLETE
        Commands::Complete { id } => {
            match manager.toggle_complete_and_save(id) {
                Ok(status) => {
                    if status {
                        display::print_success(&format!("Đã đánh dấu task {} hoàn thành!", id));
                    } else {
                        display::print_success(&format!("Đã bỏ đánh dấu hoàn thành cho task {}!", id));
                    }
                }
                Err(e) => display::print_error(&e),
            }
        }

        // DELETE
        Commands::Delete { id } => {
            match manager.delete_task_and_save(id) {
                Ok(task) => display::print_success(&format!("Đã xóa task: {}", task.title)),
                Err(e) => display::print_error(&e),
            }
        }

        // UPDATE
        Commands::Update { id, title, description, priority } => {
            // Update title/description
            if title.is_some() || description.is_some() {
                if let Err(e) = manager.update_task(id, title, description) {
                    display::print_error(&e);
                    return;
                }
            }

            // Update priority
            if let Some(p) = priority {
                if let Some(priority) = Priority::from_str(&p) {
                    if let Err(e) = manager.set_priority(id, priority) {
                        display::print_error(&e);
                        return;
                    }
                }
            }

            // Save
            if let Err(e) = manager.save_to_file() {
                display::print_error(&format!("Lỗi lưu file: {}", e));
            } else {
                display::print_success(&format!("Đã cập nhật task {}!", id));
            }
        }

        // PRIORITY
        Commands::Priority { id, priority } => {
            if let Some(p) = Priority::from_str(&priority) {
                match manager.set_priority_and_save(id, p) {
                    Ok(_) => display::print_success(&format!(
                        "Đã đặt priority {} cho task {}!",
                        priority, id
                    )),
                    Err(e) => display::print_error(&e),
                }
            } else {
                display::print_error(&format!("Priority '{}' không hợp lệ!", priority));
            }
        }

        // TAG
        Commands::Tag { id, tag } => {
            match manager.add_tag_and_save(id, tag.clone()) {
                Ok(_) => display::print_success(&format!("Đã thêm tag '{}' vào task {}!", tag, id)),
                Err(e) => display::print_error(&e),
            }
        }

        // SEARCH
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

        // OVERDUE
        Commands::Overdue => {
            let overdue = manager.get_overdue_tasks();
            if overdue.is_empty() {
                display::print_success("Không có task nào quá hạn!");
            } else {
                println!("⚠️ TASKS QUÁ HẠN:");
                display::print_task_list(&overdue, true);
            }
        }

        // STATS
        Commands::Stats => {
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
    }
}
```

---

### Bước 6: Chạy thử

**Build và test:**

```bash
# Build project
cargo build

# Xem help
cargo run -- --help

# Xem help cho lệnh add
cargo run -- add --help

# Thêm task
cargo run -- add -t "Học Rust" -d "Module 4 - CLI" -p high -g rust -g learning

# Danh sách tasks
cargo run -- list

# Danh sách tasks chưa hoàn thành
cargo run -- list --pending

# Đánh dấu hoàn thành
cargo run -- complete 1

# Tìm kiếm
cargo run -- search rust

# Thống kê
cargo run -- stats

# Interactive mode (không có arguments)
cargo run
```

---

## Cấu trúc thư mục sau Module 4

```
todo/
├── Cargo.toml
├── tasks.json
├── src/
│   ├── main.rs         # Entry point, handle commands
│   ├── task.rs         # Module 1: Task struct
│   ├── task_manager.rs # Module 2, 3: TaskManager + File I/O
│   ├── cli.rs          # Module 4: CLI definitions
│   ├── display.rs      # Module 4: Display helpers
│   └── interactive.rs  # Module 4: Interactive mode
```

---

## Tổng hợp các lệnh CLI

| Lệnh | Mô tả | Ví dụ |
|------|-------|-------|
| `add` | Thêm task | `todo add -t "Task" -d "Mô tả" -p high -g tag1` |
| `list` | Danh sách | `todo list --pending` |
| `complete` | Toggle complete | `todo complete 1` |
| `delete` | Xóa task | `todo delete 1` |
| `update` | Cập nhật | `todo update 1 -t "New title"` |
| `priority` | Đặt priority | `todo priority 1 urgent` |
| `tag` | Thêm tag | `todo tag 1 important` |
| `search` | Tìm kiếm | `todo search "bug"` |
| `overdue` | Tasks quá hạn | `todo overdue` |
| `stats` | Thống kê | `todo stats` |
| (none) | Interactive | `todo` |

---

## Bài tập tự thực hành

1. Thêm command `untag` để xóa tag khỏi task
2. Thêm option `--sort` cho lệnh `list` (sort by id, priority, created)
3. Thêm option `--verbose` cho lệnh `list` để hiển thị chi tiết
4. Implement auto-complete cho priority (low/medium/high/urgent)

---

## Tổng kết Module 4

Bạn đã học được:
- Sử dụng **Clap** để parse command line arguments
- Định nghĩa subcommands với `#[derive(Parser)]` và `#[derive(Subcommand)]`
- Xử lý optional arguments với `Option<T>`
- Đọc input từ user với `std::io`
- Tổ chức code thành nhiều modules (`cli`, `display`, `interactive`)
- Pattern: Command pattern cho CLI applications

**Tiếp theo:** Module 5 - Error Handling để xử lý lỗi chuyên nghiệp hơn
