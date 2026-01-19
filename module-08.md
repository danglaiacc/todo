# Module 8: Export/Import

## Mục tiêu
Xuất và nhập dữ liệu tasks ở nhiều định dạng: JSON, CSV, Markdown.

## Điều kiện tiên quyết
- Hoàn thành Module 1-7

## Kiến thức Rust cần nắm

### 8.1 Working with CSV
CSV (Comma-Separated Values) là format phổ biến để trao đổi dữ liệu.

```rust
// Escape fields chứa dấu phẩy hoặc quotes
fn escape_csv_field(field: &str) -> String {
    if field.contains(',') || field.contains('"') || field.contains('\n') {
        format!("\"{}\"", field.replace('"', "\"\""))
    } else {
        field.to_string()
    }
}
```

### 8.2 String Building
```rust
// Sử dụng String::push_str cho performance
let mut output = String::new();
output.push_str("Header\n");
output.push_str(&format!("Line {}\n", 1));

// Hoặc dùng Vec<String> rồi join
let lines: Vec<String> = vec!["line1".into(), "line2".into()];
let output = lines.join("\n");
```

### 8.3 CSV Parsing
```rust
// Split line respecting quotes
fn parse_csv_line(line: &str) -> Vec<String> {
    let mut fields = Vec::new();
    let mut current = String::new();
    let mut in_quotes = false;

    for c in line.chars() {
        match c {
            '"' => in_quotes = !in_quotes,
            ',' if !in_quotes => {
                fields.push(current.trim().to_string());
                current = String::new();
            }
            _ => current.push(c),
        }
    }
    fields.push(current.trim().to_string());
    fields
}
```

### 8.4 File Extensions
```rust
use std::path::Path;

let path = Path::new("file.csv");
let extension = path.extension()
    .and_then(|e| e.to_str())
    .unwrap_or("");

match extension {
    "csv" => println!("CSV file"),
    "json" => println!("JSON file"),
    "md" => println!("Markdown file"),
    _ => println!("Unknown format"),
}
```

---

## Thực hành từng bước

### Bước 1: Tạo file export.rs

**Tạo file mới:** `src/export.rs`

```rust
use std::fs;
use crate::task::Task;
use crate::error::{TaskError, TaskResult};

/// Export format enum
#[derive(Debug, Clone, Copy, PartialEq)]
pub enum ExportFormat {
    Json,
    Csv,
    Markdown,
}

impl ExportFormat {
    /// Parse từ string hoặc extension
    pub fn from_str(s: &str) -> Option<ExportFormat> {
        match s.to_lowercase().as_str() {
            "json" => Some(ExportFormat::Json),
            "csv" => Some(ExportFormat::Csv),
            "md" | "markdown" => Some(ExportFormat::Markdown),
            _ => None,
        }
    }

    /// Lấy extension file
    pub fn extension(&self) -> &'static str {
        match self {
            ExportFormat::Json => "json",
            ExportFormat::Csv => "csv",
            ExportFormat::Markdown => "md",
        }
    }
}

// ===== EXPORT FUNCTIONS =====

/// Export tasks to JSON format
pub fn export_json(tasks: &[&Task]) -> TaskResult<String> {
    serde_json::to_string_pretty(tasks)
        .map_err(|e| TaskError::JsonError(e.to_string()))
}

/// Export tasks to CSV format
pub fn export_csv(tasks: &[&Task]) -> TaskResult<String> {
    let mut output = String::new();

    // Header
    output.push_str("ID,Title,Description,Completed,Priority,Tags,CreatedAt,DueDate\n");

    // Rows
    for task in tasks {
        let row = format!(
            "{},{},{},{},{},{},{},{}\n",
            task.id,
            escape_csv_field(&task.title),
            escape_csv_field(&task.description),
            task.completed,
            task.priority.as_str(),
            escape_csv_field(&task.tags.join(";")),  // Tags separated by ;
            task.created_at.format("%Y-%m-%dT%H:%M:%SZ"),
            task.due_date
                .map(|d| d.format("%Y-%m-%dT%H:%M:%SZ").to_string())
                .unwrap_or_default(),
        );
        output.push_str(&row);
    }

    Ok(output)
}

/// Export tasks to Markdown format
pub fn export_markdown(tasks: &[&Task]) -> TaskResult<String> {
    let mut output = String::new();

    output.push_str("# Task List\n\n");
    output.push_str(&format!("_Exported: {}_\n\n", chrono::Utc::now().format("%Y-%m-%d %H:%M UTC")));

    // Group by completed status
    let (completed, pending): (Vec<_>, Vec<_>) = tasks.iter()
        .partition(|t| t.completed);

    // Pending tasks
    if !pending.is_empty() {
        output.push_str("## Pending Tasks\n\n");
        for task in pending {
            output.push_str(&format_task_markdown(task));
        }
    }

    // Completed tasks
    if !completed.is_empty() {
        output.push_str("## Completed Tasks\n\n");
        for task in completed {
            output.push_str(&format_task_markdown(task));
        }
    }

    // Statistics
    output.push_str("---\n\n");
    output.push_str(&format!("**Total:** {} tasks ({} completed, {} pending)\n",
        tasks.len(),
        completed.len(),
        pending.len()
    ));

    Ok(output)
}

/// Format một task thành markdown
fn format_task_markdown(task: &Task) -> String {
    let checkbox = if task.completed { "[x]" } else { "[ ]" };
    let priority_badge = match task.priority {
        crate::task::Priority::Urgent => "🔴 **URGENT**",
        crate::task::Priority::High => "🟠 High",
        crate::task::Priority::Medium => "🟡 Medium",
        crate::task::Priority::Low => "🟢 Low",
    };

    let mut md = String::new();

    // Title with checkbox
    md.push_str(&format!("### {} {} (ID: {})\n\n", checkbox, task.title, task.id));

    // Priority
    md.push_str(&format!("**Priority:** {}\n\n", priority_badge));

    // Description
    if !task.description.is_empty() {
        md.push_str(&format!("{}\n\n", task.description));
    }

    // Tags
    if !task.tags.is_empty() {
        let tags_str = task.tags.iter()
            .map(|t| format!("`{}`", t))
            .collect::<Vec<_>>()
            .join(" ");
        md.push_str(&format!("**Tags:** {}\n\n", tags_str));
    }

    // Dates
    md.push_str(&format!("**Created:** {}\n\n",
        task.created_at.format("%Y-%m-%d %H:%M")));

    if let Some(due) = &task.due_date {
        let overdue_mark = if task.is_overdue() { " ⚠️ OVERDUE" } else { "" };
        md.push_str(&format!("**Due:** {}{}\n\n", due.format("%Y-%m-%d %H:%M"), overdue_mark));
    }

    md.push_str("---\n\n");
    md
}

/// Escape CSV field
fn escape_csv_field(field: &str) -> String {
    if field.contains(',') || field.contains('"') || field.contains('\n') {
        format!("\"{}\"", field.replace('"', "\"\""))
    } else {
        field.to_string()
    }
}

/// Export to file với format tự động detect từ extension
pub fn export_to_file(tasks: &[&Task], filepath: &str) -> TaskResult<()> {
    let path = std::path::Path::new(filepath);

    // Detect format từ extension
    let format = path.extension()
        .and_then(|e| e.to_str())
        .and_then(ExportFormat::from_str)
        .unwrap_or(ExportFormat::Json);  // Default to JSON

    let content = match format {
        ExportFormat::Json => export_json(tasks)?,
        ExportFormat::Csv => export_csv(tasks)?,
        ExportFormat::Markdown => export_markdown(tasks)?,
    };

    fs::write(filepath, content)?;
    Ok(())
}

/// Export với format chỉ định
pub fn export_with_format(tasks: &[&Task], filepath: &str, format: ExportFormat) -> TaskResult<()> {
    let content = match format {
        ExportFormat::Json => export_json(tasks)?,
        ExportFormat::Csv => export_csv(tasks)?,
        ExportFormat::Markdown => export_markdown(tasks)?,
    };

    fs::write(filepath, content)?;
    Ok(())
}
```

---

### Bước 2: Tạo file import.rs

**Tạo file mới:** `src/import.rs`

```rust
use std::fs;
use chrono::{DateTime, Utc};
use crate::task::{Task, Priority};
use crate::error::{TaskError, TaskResult};

/// Import tasks từ JSON file
pub fn import_json(filepath: &str) -> TaskResult<Vec<Task>> {
    let content = fs::read_to_string(filepath)?;

    if content.trim().is_empty() {
        return Ok(Vec::new());
    }

    let tasks: Vec<Task> = serde_json::from_str(&content)
        .map_err(|e| TaskError::DataCorruption(format!("JSON parse error: {}", e)))?;

    // Validate tasks
    for task in &tasks {
        validate_task(task)?;
    }

    Ok(tasks)
}

/// Import tasks từ CSV file
pub fn import_csv(filepath: &str) -> TaskResult<Vec<Task>> {
    let content = fs::read_to_string(filepath)?;
    let mut tasks = Vec::new();

    let lines: Vec<&str> = content.lines().collect();

    if lines.is_empty() {
        return Ok(tasks);
    }

    // Skip header line
    for (line_num, line) in lines.iter().enumerate().skip(1) {
        if line.trim().is_empty() {
            continue;
        }

        match parse_csv_line_to_task(line) {
            Ok(task) => {
                validate_task(&task)?;
                tasks.push(task);
            }
            Err(e) => {
                return Err(TaskError::DataCorruption(
                    format!("Line {}: {}", line_num + 1, e)
                ));
            }
        }
    }

    Ok(tasks)
}

/// Parse một dòng CSV thành Task
fn parse_csv_line_to_task(line: &str) -> Result<Task, String> {
    let fields = parse_csv_fields(line);

    if fields.len() < 8 {
        return Err(format!("Expected 8 fields, got {}", fields.len()));
    }

    // Parse ID
    let id: u32 = fields[0].parse()
        .map_err(|_| format!("Invalid ID: {}", fields[0]))?;

    // Title
    let title = fields[1].clone();
    if title.trim().is_empty() {
        return Err("Title cannot be empty".into());
    }

    // Description
    let description = fields[2].clone();

    // Completed
    let completed = fields[3].to_lowercase() == "true";

    // Priority
    let priority = Priority::from_str(&fields[4])
        .ok_or_else(|| format!("Invalid priority: {}", fields[4]))?;

    // Tags (separated by ;)
    let tags: Vec<String> = if fields[5].is_empty() {
        Vec::new()
    } else {
        fields[5].split(';')
            .map(|s| s.trim().to_string())
            .filter(|s| !s.is_empty())
            .collect()
    };

    // Created at
    let created_at = parse_datetime(&fields[6])
        .ok_or_else(|| format!("Invalid created_at: {}", fields[6]))?;

    // Due date (optional)
    let due_date = if fields[7].is_empty() {
        None
    } else {
        Some(parse_datetime(&fields[7])
            .ok_or_else(|| format!("Invalid due_date: {}", fields[7]))?)
    };

    Ok(Task {
        id,
        title,
        description,
        completed,
        created_at,
        priority,
        tags,
        due_date,
    })
}

/// Parse CSV fields respecting quotes
fn parse_csv_fields(line: &str) -> Vec<String> {
    let mut fields = Vec::new();
    let mut current = String::new();
    let mut in_quotes = false;
    let mut chars = line.chars().peekable();

    while let Some(c) = chars.next() {
        match c {
            '"' => {
                if in_quotes {
                    // Check for escaped quote ""
                    if chars.peek() == Some(&'"') {
                        current.push('"');
                        chars.next();
                    } else {
                        in_quotes = false;
                    }
                } else {
                    in_quotes = true;
                }
            }
            ',' if !in_quotes => {
                fields.push(current.trim().to_string());
                current = String::new();
            }
            _ => current.push(c),
        }
    }
    fields.push(current.trim().to_string());
    fields
}

/// Parse datetime từ ISO format
fn parse_datetime(s: &str) -> Option<DateTime<Utc>> {
    // Try different formats
    if let Ok(dt) = DateTime::parse_from_rfc3339(s) {
        return Some(dt.with_timezone(&Utc));
    }

    // Try without timezone
    if let Ok(dt) = chrono::NaiveDateTime::parse_from_str(s, "%Y-%m-%dT%H:%M:%S") {
        return Some(DateTime::from_naive_utc_and_offset(dt, Utc));
    }

    if let Ok(dt) = chrono::NaiveDateTime::parse_from_str(s, "%Y-%m-%d %H:%M:%S") {
        return Some(DateTime::from_naive_utc_and_offset(dt, Utc));
    }

    None
}

/// Validate imported task
fn validate_task(task: &Task) -> TaskResult<()> {
    if task.title.trim().is_empty() {
        return Err(TaskError::EmptyTitle);
    }

    if task.title.len() > 200 {
        return Err(TaskError::TitleTooLong(task.title.len()));
    }

    for tag in &task.tags {
        if tag.len() > 50 {
            return Err(TaskError::InvalidTag(format!("Tag '{}' quá dài (max 50)", tag)));
        }
    }

    Ok(())
}

/// Auto-detect format và import
pub fn import_from_file(filepath: &str) -> TaskResult<Vec<Task>> {
    let path = std::path::Path::new(filepath);

    let extension = path.extension()
        .and_then(|e| e.to_str())
        .unwrap_or("json");

    match extension.to_lowercase().as_str() {
        "csv" => import_csv(filepath),
        "json" | _ => import_json(filepath),
    }
}
```

---

### Bước 3: Cập nhật CLI

**Sửa file:** `src/cli.rs`

Thêm commands export và import:

```rust
#[derive(Subcommand)]
pub enum Commands {
    // ... (giữ nguyên các commands khác)

    /// Xuất tasks ra file
    Export {
        /// Đường dẫn file output
        filepath: String,

        /// Format: json, csv, md (auto-detect từ extension nếu không chỉ định)
        #[arg(short, long)]
        format: Option<String>,

        /// Chỉ export tasks đã hoàn thành
        #[arg(long)]
        completed: bool,

        /// Chỉ export tasks chưa hoàn thành
        #[arg(long)]
        pending: bool,
    },

    /// Nhập tasks từ file
    Import {
        /// Đường dẫn file input
        filepath: String,

        /// Ghi đè tasks hiện có với cùng ID
        #[arg(long)]
        overwrite: bool,
    },
}
```

---

### Bước 4: Cập nhật TaskManager

**Sửa file:** `src/task_manager.rs`

Thêm import method:

```rust
impl TaskManager {
    // ... (giữ nguyên code trước)

    /// Import tasks từ danh sách
    /// Nếu overwrite = true, ghi đè task có cùng ID
    /// Nếu overwrite = false, skip task có cùng ID
    pub fn import_tasks(&mut self, tasks: Vec<Task>, overwrite: bool) -> (usize, usize) {
        let mut imported = 0;
        let mut skipped = 0;

        for task in tasks {
            let id = task.id;

            if self.tasks.contains_key(&id) {
                if overwrite {
                    self.tasks.insert(id, task);
                    imported += 1;
                } else {
                    skipped += 1;
                }
            } else {
                self.tasks.insert(id, task);
                imported += 1;
            }

            // Update next_id
            if id >= self.next_id {
                self.next_id = id + 1;
            }
        }

        (imported, skipped)
    }
}
```

---

### Bước 5: Cập nhật main.rs

**Sửa file:** `src/main.rs`

```rust
mod export;
mod import;

use export::{ExportFormat, export_to_file, export_with_format};
use import::import_from_file;

fn execute_command(manager: &mut TaskManager, command: Commands) -> Result<(), TaskError> {
    match command {
        // ... (giữ nguyên các commands khác)

        Commands::Export { filepath, format, completed, pending } => {
            // Filter tasks nếu cần
            let tasks: Vec<&Task> = if completed {
                manager.get_completed_tasks()
            } else if pending {
                manager.get_pending_tasks()
            } else {
                manager.get_all_tasks()
            };

            // Determine format
            if let Some(fmt) = format {
                let export_format = ExportFormat::from_str(&fmt)
                    .ok_or_else(|| TaskError::InvalidPriority(
                        format!("Format '{}' không hợp lệ. Chọn: json, csv, md", fmt)
                    ))?;
                export_with_format(&tasks, &filepath, export_format)?;
            } else {
                export_to_file(&tasks, &filepath)?;
            }

            display::print_success(&format!(
                "Đã export {} tasks vào '{}'",
                tasks.len(),
                filepath
            ));
        }

        Commands::Import { filepath, overwrite } => {
            // Check file exists
            if !std::path::Path::new(&filepath).exists() {
                return Err(TaskError::IoError(
                    std::io::Error::new(std::io::ErrorKind::NotFound, "File không tồn tại")
                ));
            }

            // Import
            let tasks = import_from_file(&filepath)?;

            if tasks.is_empty() {
                display::print_info("File không có task nào để import");
                return Ok(());
            }

            let (imported, skipped) = manager.import_tasks(tasks, overwrite);

            // Save
            manager.save_to_file()?;

            display::print_success(&format!(
                "Import hoàn tất: {} task(s) imported, {} skipped",
                imported,
                skipped
            ));
        }

        // ... (giữ nguyên các commands khác)
    }

    Ok(())
}
```

---

### Bước 6: Chạy thử

```bash
cargo build

# Export JSON
cargo run -- export tasks_backup.json

# Export CSV
cargo run -- export tasks_backup.csv

# Export Markdown
cargo run -- export tasks.md

# Export chỉ pending tasks
cargo run -- export pending.csv --pending

# Import từ file
cargo run -- import tasks_backup.json

# Import với overwrite
cargo run -- import other_tasks.csv --overwrite
```

---

## Ví dụ Output

### CSV Export:
```csv
ID,Title,Description,Completed,Priority,Tags,CreatedAt,DueDate
1,Học Rust,Module 8 - Export/Import,false,High,rust;learning,2024-01-15T10:00:00Z,
2,Viết báo cáo,Deadline cuối tuần,true,Medium,work;report,2024-01-14T09:00:00Z,2024-01-20T17:00:00Z
```

### Markdown Export:
```markdown
# Task List

_Exported: 2024-01-15 15:30 UTC_

## Pending Tasks

### [ ] Học Rust (ID: 1)

**Priority:** 🟠 High

Module 8 - Export/Import

**Tags:** `rust` `learning`

**Created:** 2024-01-15 10:00

---

## Completed Tasks

### [x] Viết báo cáo (ID: 2)

**Priority:** 🟡 Medium

Deadline cuối tuần

**Tags:** `work` `report`

**Created:** 2024-01-14 09:00

**Due:** 2024-01-20 17:00

---

---

**Total:** 2 tasks (1 completed, 1 pending)
```

---

## Cấu trúc thư mục sau Module 8

```
todo/
├── Cargo.toml
├── tasks.json
├── src/
│   ├── main.rs
│   ├── task.rs
│   ├── task_manager.rs  # Thêm import_tasks()
│   ├── cli.rs           # Thêm export, import commands
│   ├── display.rs
│   ├── interactive.rs
│   ├── error.rs
│   ├── filter.rs
│   ├── statistics.rs
│   ├── export.rs        # NEW: Export functions
│   └── import.rs        # NEW: Import functions
```

---

## Bài tập tự thực hành

1. Thêm export format: YAML
2. Implement merge import (giữ cả 2 versions nếu conflict)
3. Thêm option `--dry-run` cho import để preview
4. Export statistics cùng với tasks

---

## Tổng kết Module 8

Bạn đã học được:
- Làm việc với nhiều **file formats** (JSON, CSV, Markdown)
- **CSV parsing** với handling quotes và escapes
- **DateTime formatting** và parsing
- **Data validation** khi import
- Pattern: Format detection từ file extension

**Tiếp theo:** Module 9 - Configuration để quản lý cấu hình ứng dụng
