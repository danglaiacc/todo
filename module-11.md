# Module 11: Reminders & Notifications

## Mục tiêu
Thông báo tasks sắp đến hạn và quá hạn khi khởi động ứng dụng.

## Điều kiện tiên quyết
- Hoàn thành Module 1-10

## Kiến thức Rust cần nắm

### 11.1 DateTime Arithmetic
```rust
use chrono::{DateTime, Utc, Duration};

let now = Utc::now();
let tomorrow = now + Duration::days(1);
let next_week = now + Duration::days(7);

// Tính khoảng cách
let diff = due_date - now;
let hours_left = diff.num_hours();
let days_left = diff.num_days();
```

### 11.2 Enum với Data
```rust
enum Reminder {
    Overdue { days_overdue: i64 },
    DueSoon { hours_left: i64 },
    Upcoming { days_left: i64 },
}

// Pattern matching với destructuring
match reminder {
    Reminder::Overdue { days_overdue } => {
        println!("Quá hạn {} ngày", days_overdue);
    }
    Reminder::DueSoon { hours_left } => {
        println!("Còn {} giờ", hours_left);
    }
    Reminder::Upcoming { days_left } => {
        println!("Còn {} ngày", days_left);
    }
}
```

### 11.3 Sorting với Custom Key
```rust
reminders.sort_by_key(|r| {
    match r.kind {
        ReminderKind::Overdue => 0,  // Urgent first
        ReminderKind::DueSoon => 1,
        ReminderKind::Upcoming => 2,
    }
});
```

---

## Thực hành từng bước

### Bước 1: Tạo file reminders.rs

**Tạo file mới:** `src/reminders.rs`

```rust
use chrono::{DateTime, Duration, Utc};
use crate::task::Task;

/// Loại reminder
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum ReminderKind {
    /// Task đã quá hạn
    Overdue,
    /// Task sẽ đến hạn trong 24h
    DueSoon,
    /// Task sẽ đến hạn trong 7 ngày
    Upcoming,
}

impl ReminderKind {
    /// Icon cho loại reminder
    pub fn icon(&self) -> &'static str {
        match self {
            ReminderKind::Overdue => "⚠️",
            ReminderKind::DueSoon => "🔴",
            ReminderKind::Upcoming => "🟡",
        }
    }

    /// Label cho loại reminder
    pub fn label(&self) -> &'static str {
        match self {
            ReminderKind::Overdue => "QUÁ HẠN",
            ReminderKind::DueSoon => "SẮP ĐẾN HẠN",
            ReminderKind::Upcoming => "SẮP TỚI",
        }
    }
}

/// Struct chứa thông tin reminder
#[derive(Debug, Clone)]
pub struct Reminder {
    /// ID của task
    pub task_id: u32,

    /// Title của task
    pub title: String,

    /// Loại reminder
    pub kind: ReminderKind,

    /// Due date của task
    pub due_date: DateTime<Utc>,

    /// Thời gian còn lại (negative nếu quá hạn)
    pub time_left: Duration,
}

impl Reminder {
    /// Format thời gian còn lại
    pub fn time_left_str(&self) -> String {
        let total_hours = self.time_left.num_hours();

        if total_hours < 0 {
            // Quá hạn
            let hours = (-total_hours) % 24;
            let days = (-total_hours) / 24;

            if days > 0 {
                format!("{} ngày {} giờ trước", days, hours)
            } else {
                format!("{} giờ trước", hours)
            }
        } else {
            // Còn thời gian
            let hours = total_hours % 24;
            let days = total_hours / 24;

            if days > 0 {
                format!("còn {} ngày {} giờ", days, hours)
            } else if total_hours > 0 {
                format!("còn {} giờ", hours)
            } else {
                let minutes = self.time_left.num_minutes();
                if minutes > 0 {
                    format!("còn {} phút", minutes)
                } else {
                    "sắp hết hạn!".into()
                }
            }
        }
    }
}

/// Kiểm tra và tạo reminders cho danh sách tasks
pub fn check_reminders(tasks: &[&Task]) -> Vec<Reminder> {
    let now = Utc::now();
    let mut reminders = Vec::new();

    for task in tasks {
        // Bỏ qua tasks đã completed
        if task.completed {
            continue;
        }

        // Bỏ qua tasks không có due_date
        let due_date = match &task.due_date {
            Some(d) => *d,
            None => continue,
        };

        let time_left = due_date - now;
        let hours_left = time_left.num_hours();

        // Xác định loại reminder
        let kind = if hours_left < 0 {
            ReminderKind::Overdue
        } else if hours_left < 24 {
            ReminderKind::DueSoon
        } else if hours_left < 24 * 7 {
            ReminderKind::Upcoming
        } else {
            continue;  // Không tạo reminder cho tasks xa hơn 7 ngày
        };

        reminders.push(Reminder {
            task_id: task.id,
            title: task.title.clone(),
            kind,
            due_date,
            time_left,
        });
    }

    // Sort: Overdue trước, sau đó DueSoon, sau đó Upcoming
    // Trong mỗi nhóm, sort theo due_date gần nhất
    reminders.sort_by(|a, b| {
        match a.kind.cmp(&b.kind) {
            std::cmp::Ordering::Equal => {
                // Cùng kind -> so sánh due_date
                a.due_date.cmp(&b.due_date)
            }
            other => other,
        }
    });

    reminders
}

/// Đếm số reminders theo loại
pub fn count_by_kind(reminders: &[Reminder]) -> (usize, usize, usize) {
    let overdue = reminders.iter().filter(|r| r.kind == ReminderKind::Overdue).count();
    let due_soon = reminders.iter().filter(|r| r.kind == ReminderKind::DueSoon).count();
    let upcoming = reminders.iter().filter(|r| r.kind == ReminderKind::Upcoming).count();
    (overdue, due_soon, upcoming)
}

/// Hiển thị reminders
pub fn print_reminders(reminders: &[Reminder]) {
    if reminders.is_empty() {
        return;
    }

    let (overdue, due_soon, upcoming) = count_by_kind(reminders);

    println!();
    println!("╔══════════════════════════════════════════════════════════╗");
    println!("║                    🔔 REMINDERS                          ║");
    println!("╠══════════════════════════════════════════════════════════╣");

    // Overdue section
    if overdue > 0 {
        println!("║  ⚠️  QUÁ HẠN ({})                                         ║", overdue);
        println!("║  ─────────────────────────────────────────────────────── ║");
        for reminder in reminders.iter().filter(|r| r.kind == ReminderKind::Overdue) {
            println!("║    [{}] {} - {}",
                reminder.task_id,
                truncate(&reminder.title, 25),
                reminder.time_left_str()
            );
        }
        println!("║                                                          ║");
    }

    // Due soon section
    if due_soon > 0 {
        println!("║  🔴 SẮP ĐẾN HẠN - trong 24h ({})                         ║", due_soon);
        println!("║  ─────────────────────────────────────────────────────── ║");
        for reminder in reminders.iter().filter(|r| r.kind == ReminderKind::DueSoon) {
            println!("║    [{}] {} - {}",
                reminder.task_id,
                truncate(&reminder.title, 25),
                reminder.time_left_str()
            );
        }
        println!("║                                                          ║");
    }

    // Upcoming section
    if upcoming > 0 {
        println!("║  🟡 SẮP TỚI - trong 7 ngày ({})                          ║", upcoming);
        println!("║  ─────────────────────────────────────────────────────── ║");
        for reminder in reminders.iter().filter(|r| r.kind == ReminderKind::Upcoming).take(5) {
            println!("║    [{}] {} - {}",
                reminder.task_id,
                truncate(&reminder.title, 25),
                reminder.time_left_str()
            );
        }
        if upcoming > 5 {
            println!("║    ... và {} task khác", upcoming - 5);
        }
    }

    println!("╚══════════════════════════════════════════════════════════╝");
    println!();
}

/// Hiển thị reminder summary ngắn gọn
pub fn print_reminder_summary(reminders: &[Reminder]) {
    if reminders.is_empty() {
        return;
    }

    let (overdue, due_soon, upcoming) = count_by_kind(reminders);

    let mut parts = Vec::new();
    if overdue > 0 {
        parts.push(format!("⚠️ {} quá hạn", overdue));
    }
    if due_soon > 0 {
        parts.push(format!("🔴 {} sắp đến hạn", due_soon));
    }
    if upcoming > 0 {
        parts.push(format!("🟡 {} sắp tới", upcoming));
    }

    println!("📬 Reminders: {}", parts.join(" | "));
}

/// Truncate string với ellipsis
fn truncate(s: &str, max_len: usize) -> String {
    if s.len() <= max_len {
        format!("{:width$}", s, width = max_len)
    } else {
        format!("{}...", &s[..max_len - 3])
    }
}
```

---

### Bước 2: Cập nhật CLI

**Sửa file:** `src/cli.rs`

```rust
#[derive(Subcommand)]
pub enum Commands {
    // ... (giữ nguyên các commands khác)

    /// Hiển thị reminders
    Reminders {
        /// Hiển thị tất cả (bao gồm upcoming)
        #[arg(short, long)]
        all: bool,
    },

    /// Đặt due date cho task
    Due {
        /// ID của task
        id: u32,

        /// Due date (format: YYYY-MM-DD hoặc YYYY-MM-DD HH:MM)
        date: String,
    },
}
```

---

### Bước 3: Cập nhật main.rs

**Sửa file:** `src/main.rs`

```rust
mod reminders;

use reminders::{check_reminders, print_reminders, print_reminder_summary};
use chrono::NaiveDateTime;

fn main() {
    let cli = Cli::parse();

    // Load config và manager...

    // Hiển thị reminders khi khởi động (nếu không phải command cụ thể)
    if should_show_startup_reminders(&cli.command) {
        show_startup_reminders(&manager);
    }

    match cli.command {
        None => interactive::run(&mut manager, &config),
        Some(cmd) => handle_command(&mut manager, cmd, &config),
    }
}

/// Kiểm tra có nên hiển thị reminders khi startup không
fn should_show_startup_reminders(command: &Option<Commands>) -> bool {
    match command {
        None => true,  // Interactive mode -> show
        Some(Commands::List { .. }) => true,
        Some(Commands::Stats) => true,
        _ => false,  // Các commands khác không show
    }
}

/// Hiển thị reminders khi startup
fn show_startup_reminders(manager: &TaskManager) {
    let tasks = manager.get_all_tasks();
    let reminders = check_reminders(&tasks);

    if !reminders.is_empty() {
        print_reminder_summary(&reminders);
        println!();
    }
}

fn execute_command(manager: &mut TaskManager, command: Commands, config: &Config) -> TaskResult<()> {
    match command {
        // ... (giữ nguyên các commands khác)

        Commands::Reminders { all } => {
            let tasks = manager.get_all_tasks();
            let reminders = check_reminders(&tasks);

            if reminders.is_empty() {
                display::print_success("Không có reminder nào!");
                return Ok(());
            }

            let filtered: Vec<_> = if all {
                reminders
            } else {
                reminders.into_iter()
                    .filter(|r| r.kind != reminders::ReminderKind::Upcoming)
                    .collect()
            };

            print_reminders(&filtered);
        }

        Commands::Due { id, date } => {
            // Parse date
            let due_date = parse_due_date(&date)?;

            // Validate: due_date phải trong tương lai
            if due_date < chrono::Utc::now() {
                display::print_error("Due date phải trong tương lai!");
                return Ok(());
            }

            // Cập nhật task
            let task = manager.get_task_mut(id)
                .ok_or(TaskError::TaskNotFound(id))?;
            task.due_date = Some(due_date);

            if config.general.auto_save {
                manager.save_to_file()?;
            }

            display::print_success(&format!(
                "Đã đặt due date cho task {}: {}",
                id,
                due_date.format("%Y-%m-%d %H:%M")
            ));
        }

        // ...
    }

    Ok(())
}

/// Parse due date từ string
fn parse_due_date(s: &str) -> TaskResult<DateTime<Utc>> {
    // Try full format: YYYY-MM-DD HH:MM
    if let Ok(dt) = NaiveDateTime::parse_from_str(s, "%Y-%m-%d %H:%M") {
        return Ok(DateTime::from_naive_utc_and_offset(dt, Utc));
    }

    // Try date only: YYYY-MM-DD (set time to 23:59)
    if let Ok(date) = chrono::NaiveDate::parse_from_str(s, "%Y-%m-%d") {
        let dt = date.and_hms_opt(23, 59, 0).unwrap();
        return Ok(DateTime::from_naive_utc_and_offset(dt, Utc));
    }

    // Try relative: +1d, +2w, etc.
    if s.starts_with('+') {
        let now = Utc::now();
        let rest = &s[1..];

        if let Some(days) = rest.strip_suffix('d') {
            if let Ok(n) = days.parse::<i64>() {
                return Ok(now + Duration::days(n));
            }
        }

        if let Some(weeks) = rest.strip_suffix('w') {
            if let Ok(n) = weeks.parse::<i64>() {
                return Ok(now + Duration::weeks(n));
            }
        }

        if let Some(hours) = rest.strip_suffix('h') {
            if let Ok(n) = hours.parse::<i64>() {
                return Ok(now + Duration::hours(n));
            }
        }
    }

    Err(TaskError::DataCorruption(format!(
        "Format date không hợp lệ: '{}'. Sử dụng: YYYY-MM-DD, YYYY-MM-DD HH:MM, +1d, +1w",
        s
    )))
}
```

---

### Bước 4: Chạy thử

```bash
cargo build

# Đặt due date cho task
cargo run -- due 1 2024-01-20
cargo run -- due 2 "2024-01-18 14:00"
cargo run -- due 3 +1d   # Ngày mai
cargo run -- due 4 +2w   # 2 tuần nữa

# Xem reminders
cargo run -- reminders
cargo run -- reminders --all

# List với reminder summary
cargo run -- list
```

---

## Cấu trúc thư mục sau Module 11

```
todo/
├── src/
│   ├── main.rs
│   ├── task.rs
│   ├── task_manager.rs
│   ├── cli.rs           # Thêm reminders, due commands
│   ├── ...
│   └── reminders.rs     # NEW: Reminder system
```

---

## Bài tập tự thực hành

1. Thêm desktop notification với `notify-rust` crate
2. Implement snooze functionality
3. Thêm recurring reminders
4. Export reminders to calendar (ICS format)

---

## Tổng kết Module 11

Bạn đã học được:
- **DateTime arithmetic** với chrono
- Enum với associated data
- Custom sorting với multiple criteria
- Relative date parsing (+1d, +2w)
- Pattern: Notification/Reminder system

**Tiếp theo:** Module 12 - Task Templates
