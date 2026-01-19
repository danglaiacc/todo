# Module 7: Statistics

## Mục tiêu
Tính toán và hiển thị thống kê chi tiết về tasks: tổng số, tỷ lệ hoàn thành, phân bổ theo priority, v.v.

## Điều kiện tiên quyết
- Hoàn thành Module 1-6

## Kiến thức Rust cần nắm

### 7.1 Structs với Computed Fields
```rust
struct Stats {
    total: usize,
    completed: usize,
}

impl Stats {
    // Method tính toán từ fields khác
    fn completion_rate(&self) -> f64 {
        if self.total == 0 {
            0.0
        } else {
            (self.completed as f64 / self.total as f64) * 100.0
        }
    }
}
```

### 7.2 Type Casting
```rust
let int_val: i32 = 42;
let float_val = int_val as f64;  // 42.0

let usize_val: usize = 10;
let float_val = usize_val as f64;  // 10.0

// Formatting floats
println!("{:.1}%", 75.5678);  // "75.6%"
println!("{:.2}", 3.14159);   // "3.14"
```

### 7.3 HashMap for Counting
```rust
use std::collections::HashMap;

let items = vec!["a", "b", "a", "c", "a", "b"];
let mut counts: HashMap<&str, usize> = HashMap::new();

for item in items {
    *counts.entry(item).or_insert(0) += 1;
}
// {"a": 3, "b": 2, "c": 1}
```

### 7.4 Iteration với fold
```rust
let numbers = vec![1, 2, 3, 4, 5];

// Sum
let sum: i32 = numbers.iter().fold(0, |acc, &x| acc + x);  // 15

// Count with condition
let count = numbers.iter().fold(0, |acc, &x| {
    if x > 2 { acc + 1 } else { acc }
});  // 3
```

---

## Thực hành từng bước

### Bước 1: Tạo file statistics.rs

**Tạo file mới:** `src/statistics.rs`

```rust
use std::collections::HashMap;
use crate::task::{Task, Priority};

/// Struct chứa thống kê theo priority
#[derive(Debug, Clone, Default)]
pub struct PriorityStats {
    pub low: usize,
    pub medium: usize,
    pub high: usize,
    pub urgent: usize,
}

impl PriorityStats {
    pub fn new() -> Self {
        PriorityStats::default()
    }

    /// Tổng tất cả priorities
    pub fn total(&self) -> usize {
        self.low + self.medium + self.high + self.urgent
    }
}

/// Struct chứa thống kê tags
#[derive(Debug, Clone, Default)]
pub struct TagStats {
    /// Map từ tag name -> số lượng tasks có tag đó
    pub tag_counts: HashMap<String, usize>,
}

impl TagStats {
    pub fn new() -> Self {
        TagStats::default()
    }

    /// Lấy top N tags phổ biến nhất
    pub fn top_tags(&self, n: usize) -> Vec<(&String, &usize)> {
        let mut tags: Vec<_> = self.tag_counts.iter().collect();
        tags.sort_by(|a, b| b.1.cmp(a.1));  // Sort descending by count
        tags.into_iter().take(n).collect()
    }

    /// Tổng số tags unique
    pub fn unique_tags(&self) -> usize {
        self.tag_counts.len()
    }
}

/// Struct chính chứa tất cả thống kê
#[derive(Debug, Clone)]
pub struct Statistics {
    /// Tổng số tasks
    pub total: usize,

    /// Số tasks đã hoàn thành
    pub completed: usize,

    /// Số tasks chưa hoàn thành
    pub pending: usize,

    /// Số tasks quá hạn
    pub overdue: usize,

    /// Thống kê theo priority
    pub by_priority: PriorityStats,

    /// Thống kê theo tags
    pub by_tags: TagStats,

    /// Số tasks có due date
    pub with_due_date: usize,

    /// Số tasks không có due date
    pub without_due_date: usize,
}

impl Statistics {
    /// Tính toán thống kê từ danh sách tasks
    pub fn calculate(tasks: &[&Task]) -> Self {
        let total = tasks.len();
        let mut completed = 0;
        let mut overdue = 0;
        let mut with_due_date = 0;

        let mut by_priority = PriorityStats::new();
        let mut tag_counts: HashMap<String, usize> = HashMap::new();

        for task in tasks {
            // Count completed
            if task.completed {
                completed += 1;
            }

            // Count overdue
            if task.is_overdue() {
                overdue += 1;
            }

            // Count due dates
            if task.due_date.is_some() {
                with_due_date += 1;
            }

            // Count by priority
            match task.priority {
                Priority::Low => by_priority.low += 1,
                Priority::Medium => by_priority.medium += 1,
                Priority::High => by_priority.high += 1,
                Priority::Urgent => by_priority.urgent += 1,
            }

            // Count tags
            for tag in &task.tags {
                *tag_counts.entry(tag.clone()).or_insert(0) += 1;
            }
        }

        Statistics {
            total,
            completed,
            pending: total - completed,
            overdue,
            by_priority,
            by_tags: TagStats { tag_counts },
            with_due_date,
            without_due_date: total - with_due_date,
        }
    }

    /// Tính tỷ lệ hoàn thành (%)
    pub fn completion_rate(&self) -> f64 {
        if self.total == 0 {
            0.0
        } else {
            (self.completed as f64 / self.total as f64) * 100.0
        }
    }

    /// Tính tỷ lệ quá hạn trong pending tasks (%)
    pub fn overdue_rate(&self) -> f64 {
        if self.pending == 0 {
            0.0
        } else {
            (self.overdue as f64 / self.pending as f64) * 100.0
        }
    }

    /// Tính % cho mỗi priority
    pub fn priority_percentages(&self) -> (f64, f64, f64, f64) {
        if self.total == 0 {
            return (0.0, 0.0, 0.0, 0.0);
        }

        let total = self.total as f64;
        (
            (self.by_priority.low as f64 / total) * 100.0,
            (self.by_priority.medium as f64 / total) * 100.0,
            (self.by_priority.high as f64 / total) * 100.0,
            (self.by_priority.urgent as f64 / total) * 100.0,
        )
    }
}

/// Hiển thị thống kê ra console
pub fn print_statistics(stats: &Statistics) {
    println!();
    println!("╔══════════════════════════════════════════════════════════╗");
    println!("║                    📊 TASK STATISTICS                    ║");
    println!("╠══════════════════════════════════════════════════════════╣");

    // Overview
    println!("║  📋 TỔNG QUAN                                            ║");
    println!("║  ─────────────────────────────────────────────────────── ║");
    println!("║    Tổng số tasks:      {:>5}                             ║", stats.total);
    println!("║    Đã hoàn thành:      {:>5}  ({:>5.1}%)                   ║",
        stats.completed, stats.completion_rate());
    println!("║    Chưa hoàn thành:    {:>5}                             ║", stats.pending);
    println!("║    Quá hạn:            {:>5}  ({:>5.1}% of pending)        ║",
        stats.overdue, stats.overdue_rate());

    // Priority breakdown
    println!("╠══════════════════════════════════════════════════════════╣");
    println!("║  🎯 THEO PRIORITY                                        ║");
    println!("║  ─────────────────────────────────────────────────────── ║");

    let (low_pct, med_pct, high_pct, urgent_pct) = stats.priority_percentages();

    println!("║    🔴 Urgent:  {:>3}  {:>5.1}%  {}",
        stats.by_priority.urgent, urgent_pct, progress_bar(urgent_pct, 20));
    println!("║    🟠 High:    {:>3}  {:>5.1}%  {}",
        stats.by_priority.high, high_pct, progress_bar(high_pct, 20));
    println!("║    🟡 Medium:  {:>3}  {:>5.1}%  {}",
        stats.by_priority.medium, med_pct, progress_bar(med_pct, 20));
    println!("║    🟢 Low:     {:>3}  {:>5.1}%  {}",
        stats.by_priority.low, low_pct, progress_bar(low_pct, 20));

    // Due dates
    println!("╠══════════════════════════════════════════════════════════╣");
    println!("║  📅 DUE DATES                                            ║");
    println!("║  ─────────────────────────────────────────────────────── ║");
    println!("║    Có deadline:        {:>5}                             ║", stats.with_due_date);
    println!("║    Không có deadline:  {:>5}                             ║", stats.without_due_date);

    // Top tags
    if !stats.by_tags.tag_counts.is_empty() {
        println!("╠══════════════════════════════════════════════════════════╣");
        println!("║  🏷️  TOP TAGS                                            ║");
        println!("║  ─────────────────────────────────────────────────────── ║");

        for (tag, count) in stats.by_tags.top_tags(5) {
            println!("║    {:<20} {:>3} task(s)                       ║", tag, count);
        }

        println!("║                                                          ║");
        println!("║    (Tổng {} tags khác nhau)                              ║",
            stats.by_tags.unique_tags());
    }

    println!("╚══════════════════════════════════════════════════════════╝");
    println!();
}

/// Tạo progress bar đơn giản
fn progress_bar(percentage: f64, width: usize) -> String {
    let filled = ((percentage / 100.0) * width as f64).round() as usize;
    let empty = width.saturating_sub(filled);

    format!("[{}{}]", "█".repeat(filled), "░".repeat(empty))
}

/// Hiển thị thống kê dạng compact
pub fn print_statistics_compact(stats: &Statistics) {
    println!("📊 Thống kê: {} tasks ({} done, {} pending, {} overdue)",
        stats.total,
        stats.completed,
        stats.pending,
        stats.overdue
    );
    println!("   Completion rate: {:.1}%", stats.completion_rate());
}
```

---

### Bước 2: Thêm method vào TaskManager

**Sửa file:** `src/task_manager.rs`

```rust
use crate::statistics::Statistics;

impl TaskManager {
    // ... (giữ nguyên code trước) ...

    /// Lấy thống kê
    pub fn get_statistics(&self) -> Statistics {
        let tasks: Vec<&Task> = self.tasks.values().collect();
        Statistics::calculate(&tasks)
    }
}
```

---

### Bước 3: Cập nhật main.rs

**Sửa file:** `src/main.rs`

Thêm module và cập nhật command Stats:

```rust
mod statistics;  // Thêm module

use statistics::{Statistics, print_statistics};

fn execute_command(manager: &mut TaskManager, command: Commands) -> Result<(), TaskError> {
    match command {
        // ... (giữ nguyên các commands khác)

        Commands::Stats => {
            let stats = manager.get_statistics();
            print_statistics(&stats);
        }

        // ... (giữ nguyên các commands khác)
    }

    Ok(())
}
```

---

### Bước 4: Cập nhật interactive mode

**Sửa file:** `src/interactive.rs`

Thêm menu option cho statistics:

```rust
use crate::statistics::{print_statistics, print_statistics_compact};

fn print_menu() {
    println!("┌─────────────────────────────────────────┐");
    println!("│  1. ➕ Thêm task mới                    │");
    println!("│  2. 📋 Xem danh sách tasks              │");
    println!("│  3. ✅ Đánh dấu hoàn thành              │");
    println!("│  4. ✏️  Sửa task                        │");
    println!("│  5. 🗑️  Xóa task                        │");
    println!("│  6. 🔍 Tìm kiếm                         │");
    println!("│  7. 📊 Thống kê                         │");  // NEW
    println!("│  8. 🚪 Thoát (và lưu)                   │");
    println!("└─────────────────────────────────────────┘");
}

pub fn run(manager: &mut TaskManager) {
    // ...

    loop {
        print_menu();
        let choice = read_input("Chọn chức năng (1-8): ");

        match choice.as_str() {
            // ...
            "7" => show_statistics(manager),
            "8" | "q" | "Q" => {
                // Thoát
                break;
            }
            // ...
        }
    }
}

fn show_statistics(manager: &TaskManager) {
    let stats = manager.get_statistics();
    print_statistics(&stats);
}
```

---

### Bước 5: Chạy thử

```bash
cargo build
cargo run -- stats

# Hoặc interactive mode
cargo run
# Chọn 7 (Thống kê)
```

**Output mẫu:**
```
╔══════════════════════════════════════════════════════════╗
║                    📊 TASK STATISTICS                    ║
╠══════════════════════════════════════════════════════════╣
║  📋 TỔNG QUAN                                            ║
║  ─────────────────────────────────────────────────────── ║
║    Tổng số tasks:         10                             ║
║    Đã hoàn thành:          4  ( 40.0%)                   ║
║    Chưa hoàn thành:        6                             ║
║    Quá hạn:                2  ( 33.3% of pending)        ║
╠══════════════════════════════════════════════════════════╣
║  🎯 THEO PRIORITY                                        ║
║  ─────────────────────────────────────────────────────── ║
║    🔴 Urgent:    2   20.0%  [████░░░░░░░░░░░░░░░░]
║    🟠 High:      3   30.0%  [██████░░░░░░░░░░░░░░]
║    🟡 Medium:    4   40.0%  [████████░░░░░░░░░░░░]
║    🟢 Low:       1   10.0%  [██░░░░░░░░░░░░░░░░░░]
╠══════════════════════════════════════════════════════════╣
║  📅 DUE DATES                                            ║
║  ─────────────────────────────────────────────────────── ║
║    Có deadline:            5                             ║
║    Không có deadline:      5                             ║
╠══════════════════════════════════════════════════════════╣
║  🏷️  TOP TAGS                                            ║
║  ─────────────────────────────────────────────────────── ║
║    work                   5 task(s)                      ║
║    urgent                 3 task(s)                      ║
║    bug                    2 task(s)                      ║
║                                                          ║
║    (Tổng 8 tags khác nhau)                               ║
╚══════════════════════════════════════════════════════════╝
```

---

## Cấu trúc thư mục sau Module 7

```
todo/
├── Cargo.toml
├── tasks.json
├── src/
│   ├── main.rs
│   ├── task.rs
│   ├── task_manager.rs  # Thêm get_statistics()
│   ├── cli.rs
│   ├── display.rs
│   ├── interactive.rs   # Thêm statistics menu
│   ├── error.rs
│   ├── filter.rs
│   └── statistics.rs    # NEW: Statistics calculation
```

---

## Bài tập tự thực hành

1. Thêm thống kê về "tasks completed this week"
2. Thêm average time to complete (nếu có completed_at field)
3. Export statistics to JSON format
4. Thêm chart ASCII đơn giản (bar chart)

---

## Tổng kết Module 7

Bạn đã học được:
- Tạo **data structs** cho statistics
- **Type casting** giữa integer và float
- Sử dụng **HashMap** để đếm occurrences
- **Formatting** output với width và precision
- Tạo **progress bar** đơn giản với Unicode characters
- Pattern: Tách logic tính toán và display

**Tiếp theo:** Module 8 - Export/Import để xuất và nhập dữ liệu
