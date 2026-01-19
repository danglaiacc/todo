# Module 6: Filter & Search

## Mục tiêu
Xây dựng hệ thống lọc và tìm kiếm tasks với Filter Builder pattern và các tiêu chí kết hợp.

## Điều kiện tiên quyết
- Hoàn thành Module 1-5

## Kiến thức Rust cần nắm

### 6.1 Builder Pattern
Builder pattern cho phép xây dựng object phức tạp từng bước:

```rust
struct QueryBuilder {
    filters: Vec<Filter>,
}

impl QueryBuilder {
    fn new() -> Self {
        QueryBuilder { filters: vec![] }
    }

    fn where_name(mut self, name: &str) -> Self {
        self.filters.push(Filter::Name(name.to_string()));
        self
    }

    fn where_age(mut self, age: u32) -> Self {
        self.filters.push(Filter::Age(age));
        self
    }

    fn build(self) -> Query {
        Query { filters: self.filters }
    }
}

// Sử dụng
let query = QueryBuilder::new()
    .where_name("Alice")
    .where_age(30)
    .build();
```

### 6.2 Closures và Higher-Order Functions
```rust
// Closure
let add = |a, b| a + b;
let result = add(1, 2);  // 3

// Higher-order function - nhận closure làm parameter
fn apply<F>(f: F, x: i32) -> i32
where
    F: Fn(i32) -> i32,
{
    f(x)
}

let doubled = apply(|x| x * 2, 5);  // 10
```

### 6.3 Iterator Combinators
```rust
let numbers = vec![1, 2, 3, 4, 5];

// filter: giữ lại phần tử thỏa điều kiện
let evens: Vec<i32> = numbers.iter()
    .filter(|&&x| x % 2 == 0)
    .cloned()
    .collect();  // [2, 4]

// map: transform mỗi phần tử
let doubled: Vec<i32> = numbers.iter()
    .map(|&x| x * 2)
    .collect();  // [2, 4, 6, 8, 10]

// chain nhiều operations
let result: Vec<i32> = numbers.iter()
    .filter(|&&x| x > 2)
    .map(|&x| x * 2)
    .collect();  // [6, 8, 10]
```

### 6.4 Ordering và Sorting
```rust
use std::cmp::Ordering;

// Sort với custom comparator
let mut items = vec![3, 1, 4, 1, 5];
items.sort();  // [1, 1, 3, 4, 5]

// Sort by key
items.sort_by_key(|&x| std::cmp::Reverse(x));  // Descending

// Sort with custom function
items.sort_by(|a, b| b.cmp(a));  // Descending
```

---

## Thực hành từng bước

### Bước 1: Tạo file filter.rs

**Tạo file mới:** `src/filter.rs`

```rust
use chrono::{DateTime, Utc};
use crate::task::{Task, Priority};

/// Enum định nghĩa cách sắp xếp
#[derive(Debug, Clone, Copy, PartialEq)]
pub enum SortBy {
    Id,
    Title,
    Priority,
    CreatedAt,
    DueDate,
}

/// Enum định nghĩa thứ tự sắp xếp
#[derive(Debug, Clone, Copy, PartialEq)]
pub enum SortOrder {
    Ascending,
    Descending,
}

impl SortBy {
    /// Parse từ string
    pub fn from_str(s: &str) -> Option<SortBy> {
        match s.to_lowercase().as_str() {
            "id" => Some(SortBy::Id),
            "title" => Some(SortBy::Title),
            "priority" => Some(SortBy::Priority),
            "created" | "created_at" => Some(SortBy::CreatedAt),
            "due" | "due_date" => Some(SortBy::DueDate),
            _ => None,
        }
    }
}

impl SortOrder {
    /// Parse từ string
    pub fn from_str(s: &str) -> Option<SortOrder> {
        match s.to_lowercase().as_str() {
            "asc" | "ascending" => Some(SortOrder::Ascending),
            "desc" | "descending" => Some(SortOrder::Descending),
            _ => None,
        }
    }
}

/// Struct chứa các tiêu chí lọc
#[derive(Debug, Clone, Default)]
pub struct Filter {
    /// Lọc theo trạng thái hoàn thành
    pub completed: Option<bool>,

    /// Lọc theo priority
    pub priority: Option<Priority>,

    /// Lọc theo tags (task phải có TẤT CẢ các tags này)
    pub tags: Vec<String>,

    /// Tìm kiếm text trong title/description
    pub search_text: Option<String>,

    /// Chỉ lấy tasks quá hạn
    pub overdue_only: bool,

    /// Tasks có due_date trước ngày này
    pub due_before: Option<DateTime<Utc>>,

    /// Tasks có due_date sau ngày này
    pub due_after: Option<DateTime<Utc>>,
}

impl Filter {
    /// Tạo filter mới (rỗng - không lọc gì)
    pub fn new() -> Self {
        Filter::default()
    }

    /// Builder: lọc theo completed status
    pub fn completed(mut self, completed: bool) -> Self {
        self.completed = Some(completed);
        self
    }

    /// Builder: lọc theo priority
    pub fn priority(mut self, priority: Priority) -> Self {
        self.priority = Some(priority);
        self
    }

    /// Builder: thêm tag để lọc
    pub fn with_tag(mut self, tag: String) -> Self {
        self.tags.push(tag);
        self
    }

    /// Builder: thêm nhiều tags
    pub fn with_tags(mut self, tags: Vec<String>) -> Self {
        self.tags.extend(tags);
        self
    }

    /// Builder: tìm kiếm text
    pub fn search(mut self, text: String) -> Self {
        self.search_text = Some(text);
        self
    }

    /// Builder: chỉ tasks quá hạn
    pub fn overdue_only(mut self) -> Self {
        self.overdue_only = true;
        self
    }

    /// Builder: due_date trước ngày
    pub fn due_before(mut self, date: DateTime<Utc>) -> Self {
        self.due_before = Some(date);
        self
    }

    /// Builder: due_date sau ngày
    pub fn due_after(mut self, date: DateTime<Utc>) -> Self {
        self.due_after = Some(date);
        self
    }

    /// Kiểm tra task có match filter không
    pub fn matches(&self, task: &Task) -> bool {
        // Check completed
        if let Some(completed) = self.completed {
            if task.completed != completed {
                return false;
            }
        }

        // Check priority
        if let Some(ref priority) = self.priority {
            if task.priority != *priority {
                return false;
            }
        }

        // Check tags (task phải có TẤT CẢ các tags)
        for tag in &self.tags {
            if !task.has_tag(tag) {
                return false;
            }
        }

        // Check search text (trong title HOẶC description)
        if let Some(ref search) = self.search_text {
            let search_lower = search.to_lowercase();
            let in_title = task.title.to_lowercase().contains(&search_lower);
            let in_desc = task.description.to_lowercase().contains(&search_lower);

            if !in_title && !in_desc {
                return false;
            }
        }

        // Check overdue
        if self.overdue_only && !task.is_overdue() {
            return false;
        }

        // Check due_before
        if let Some(ref due_before) = self.due_before {
            match &task.due_date {
                Some(due) if due <= due_before => {}  // OK
                _ => return false,  // Không có due_date hoặc sau due_before
            }
        }

        // Check due_after
        if let Some(ref due_after) = self.due_after {
            match &task.due_date {
                Some(due) if due >= due_after => {}  // OK
                _ => return false,
            }
        }

        true  // Tất cả điều kiện đều thỏa
    }

    /// Kiểm tra filter có rỗng không (không lọc gì)
    pub fn is_empty(&self) -> bool {
        self.completed.is_none()
            && self.priority.is_none()
            && self.tags.is_empty()
            && self.search_text.is_none()
            && !self.overdue_only
            && self.due_before.is_none()
            && self.due_after.is_none()
    }
}

/// Sắp xếp danh sách tasks
pub fn sort_tasks(tasks: &mut [&Task], sort_by: SortBy, order: SortOrder) {
    tasks.sort_by(|a, b| {
        let cmp = match sort_by {
            SortBy::Id => a.id.cmp(&b.id),
            SortBy::Title => a.title.to_lowercase().cmp(&b.title.to_lowercase()),
            SortBy::Priority => {
                // Priority cao hơn = số lớn hơn = đứng trước
                (b.priority as u8).cmp(&(a.priority as u8))
            }
            SortBy::CreatedAt => a.created_at.cmp(&b.created_at),
            SortBy::DueDate => {
                // Tasks có due_date đứng trước, None đứng sau
                match (&a.due_date, &b.due_date) {
                    (Some(a_due), Some(b_due)) => a_due.cmp(b_due),
                    (Some(_), None) => std::cmp::Ordering::Less,
                    (None, Some(_)) => std::cmp::Ordering::Greater,
                    (None, None) => std::cmp::Ordering::Equal,
                }
            }
        };

        // Đảo ngược nếu descending
        match order {
            SortOrder::Ascending => cmp,
            SortOrder::Descending => cmp.reverse(),
        }
    });
}

/// Filter và sort tasks trong một lần
pub fn filter_and_sort<'a>(
    tasks: Vec<&'a Task>,
    filter: &Filter,
    sort_by: SortBy,
    order: SortOrder,
) -> Vec<&'a Task> {
    let mut filtered: Vec<&Task> = tasks
        .into_iter()
        .filter(|task| filter.matches(task))
        .collect();

    sort_tasks(&mut filtered, sort_by, order);
    filtered
}
```

**Giải thích chi tiết:**

1. **`#[derive(Default)]`:** Tự động implement `Default` trait, tạo struct với giá trị mặc định

2. **Builder methods:**
   - Nhận `mut self` (ownership)
   - Trả về `Self`
   - Cho phép method chaining

3. **`matches(&self, task: &Task) -> bool`:**
   - Kiểm tra từng điều kiện
   - Return `false` ngay khi gặp điều kiện không thỏa (short-circuit)
   - Return `true` nếu tất cả thỏa

4. **`sort_tasks`:**
   - Nhận mutable slice `&mut [&Task]`
   - Sắp xếp in-place
   - Custom comparator cho từng loại sort

---

### Bước 2: Thêm filter methods vào TaskManager

**Sửa file:** `src/task_manager.rs`

Thêm imports và methods:

```rust
use crate::filter::{Filter, SortBy, SortOrder, sort_tasks, filter_and_sort};

impl TaskManager {
    // ... (giữ nguyên code trước) ...

    // ===== FILTER & SEARCH =====

    /// Lọc tasks theo filter
    pub fn filter_tasks(&self, filter: &Filter) -> Vec<&Task> {
        self.tasks.values()
            .filter(|task| filter.matches(task))
            .collect()
    }

    /// Tìm kiếm tasks theo query string
    pub fn search_tasks(&self, query: &str) -> Vec<&Task> {
        let query_lower = query.to_lowercase();

        self.tasks.values()
            .filter(|task| {
                task.title.to_lowercase().contains(&query_lower)
                    || task.description.to_lowercase().contains(&query_lower)
                    || task.tags.iter().any(|t| t.to_lowercase().contains(&query_lower))
            })
            .collect()
    }

    /// Lấy tasks đã sort
    pub fn get_sorted_tasks(&self, sort_by: SortBy, order: SortOrder) -> Vec<&Task> {
        let mut tasks: Vec<&Task> = self.tasks.values().collect();
        sort_tasks(&mut tasks, sort_by, order);
        tasks
    }

    /// Lọc và sort trong một lần
    pub fn filter_and_sort_tasks(
        &self,
        filter: &Filter,
        sort_by: SortBy,
        order: SortOrder,
    ) -> Vec<&Task> {
        filter_and_sort(
            self.tasks.values().collect(),
            filter,
            sort_by,
            order,
        )
    }

    /// Tìm kiếm nâng cao với nhiều tiêu chí
    pub fn advanced_search(
        &self,
        query: Option<&str>,
        priority: Option<Priority>,
        completed: Option<bool>,
        tags: Vec<String>,
    ) -> Vec<&Task> {
        let mut filter = Filter::new();

        if let Some(q) = query {
            filter = filter.search(q.to_string());
        }

        if let Some(p) = priority {
            filter = filter.priority(p);
        }

        if let Some(c) = completed {
            filter = filter.completed(c);
        }

        if !tags.is_empty() {
            filter = filter.with_tags(tags);
        }

        self.filter_tasks(&filter)
    }
}
```

---

### Bước 3: Cập nhật CLI để hỗ trợ filter & sort

**Sửa file:** `src/cli.rs`

Cập nhật `Commands::List`:

```rust
#[derive(Subcommand)]
pub enum Commands {
    // ... (các commands khác giữ nguyên)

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

        /// Tìm kiếm trong title/description
        #[arg(short = 'q', long = "query")]
        query: Option<String>,

        /// Sắp xếp theo: id, title, priority, created, due
        #[arg(short, long, default_value = "id")]
        sort: String,

        /// Thứ tự: asc, desc
        #[arg(long, default_value = "asc")]
        order: String,

        /// Chỉ hiện tasks quá hạn
        #[arg(long)]
        overdue: bool,
    },

    // Thêm command filter mới
    /// Lọc tasks với nhiều tiêu chí
    Filter {
        /// Tìm kiếm text
        #[arg(short = 'q', long)]
        query: Option<String>,

        /// Priority: low, medium, high, urgent
        #[arg(short, long)]
        priority: Option<String>,

        /// Tags (có thể nhiều)
        #[arg(short = 'g', long = "tag")]
        tags: Vec<String>,

        /// Chỉ pending
        #[arg(long)]
        pending: bool,

        /// Chỉ completed
        #[arg(long)]
        completed: bool,

        /// Chỉ overdue
        #[arg(long)]
        overdue: bool,

        /// Sort by: id, title, priority, created, due
        #[arg(short, long, default_value = "priority")]
        sort: String,

        /// Order: asc, desc
        #[arg(long, default_value = "desc")]
        order: String,
    },

    // ... (các commands khác)
}
```

---

### Bước 4: Cập nhật main.rs để handle filter command

**Sửa file:** `src/main.rs`

Thêm vào function `execute_command`:

```rust
mod filter;  // Thêm module

use filter::{Filter, SortBy, SortOrder};

fn execute_command(manager: &mut TaskManager, command: Commands) -> Result<(), TaskError> {
    match command {
        // ... (giữ nguyên các commands khác)

        // Cập nhật LIST
        Commands::List { pending, completed, priority, tag, query, sort, order, overdue } => {
            // Build filter
            let mut filter = Filter::new();

            if pending {
                filter = filter.completed(false);
            } else if completed {
                filter = filter.completed(true);
            }

            if let Some(p) = priority {
                let priority = Priority::from_str(&p)
                    .ok_or_else(|| TaskError::InvalidPriority(p))?;
                filter = filter.priority(priority);
            }

            if let Some(t) = tag {
                filter = filter.with_tag(t);
            }

            if let Some(q) = query {
                filter = filter.search(q);
            }

            if overdue {
                filter = filter.overdue_only();
            }

            // Parse sort options
            let sort_by = SortBy::from_str(&sort).unwrap_or(SortBy::Id);
            let sort_order = SortOrder::from_str(&order).unwrap_or(SortOrder::Ascending);

            // Filter and sort
            let tasks = manager.filter_and_sort_tasks(&filter, sort_by, sort_order);

            display::print_task_list(&tasks, false);
        }

        // Thêm FILTER command
        Commands::Filter { query, priority, tags, pending, completed, overdue, sort, order } => {
            let mut filter = Filter::new();

            if let Some(q) = query {
                filter = filter.search(q);
            }

            if let Some(p) = priority {
                let priority = Priority::from_str(&p)
                    .ok_or_else(|| TaskError::InvalidPriority(p))?;
                filter = filter.priority(priority);
            }

            if !tags.is_empty() {
                filter = filter.with_tags(tags);
            }

            if pending {
                filter = filter.completed(false);
            } else if completed {
                filter = filter.completed(true);
            }

            if overdue {
                filter = filter.overdue_only();
            }

            let sort_by = SortBy::from_str(&sort).unwrap_or(SortBy::Priority);
            let sort_order = SortOrder::from_str(&order).unwrap_or(SortOrder::Descending);

            let tasks = manager.filter_and_sort_tasks(&filter, sort_by, sort_order);

            if tasks.is_empty() {
                display::print_info("Không tìm thấy task nào phù hợp");
            } else {
                println!("Tìm thấy {} task(s):", tasks.len());
                display::print_task_list(&tasks, false);
            }
        }

        // ... (các commands khác)
    }

    Ok(())
}
```

---

### Bước 5: Chạy thử

```bash
cargo build

# List với filter
cargo run -- list --pending
cargo run -- list --priority high
cargo run -- list -g urgent
cargo run -- list -q "bug"
cargo run -- list --sort priority --order desc

# Filter command
cargo run -- filter -q "bug" -p high --pending
cargo run -- filter -g work -g urgent --sort due

# Kết hợp nhiều tiêu chí
cargo run -- list --pending --priority high --sort priority --order desc
```

---

## Ví dụ sử dụng Filter Builder

```rust
// Trong code
let filter = Filter::new()
    .completed(false)           // Chưa hoàn thành
    .priority(Priority::High)   // Priority cao
    .with_tag("urgent".into())  // Có tag "urgent"
    .search("bug".into());      // Chứa từ "bug"

let tasks = manager.filter_tasks(&filter);
```

---

## Cấu trúc thư mục sau Module 6

```
todo/
├── Cargo.toml
├── tasks.json
├── src/
│   ├── main.rs
│   ├── task.rs
│   ├── task_manager.rs  # Thêm filter methods
│   ├── cli.rs           # Cập nhật list, thêm filter command
│   ├── display.rs
│   ├── interactive.rs
│   ├── error.rs
│   └── filter.rs        # NEW: Filter & Sort logic
```

---

## Bài tập tự thực hành

1. Thêm filter `created_after` và `created_before` để lọc theo ngày tạo
2. Implement `any_tag` (OR logic thay vì AND cho tags)
3. Thêm option `--limit` để giới hạn số kết quả
4. Implement saved filters (lưu filter config để dùng lại)

---

## Tổng kết Module 6

Bạn đã học được:
- **Builder Pattern** để tạo object phức tạp từng bước
- **Iterator combinators**: `filter`, `map`, `collect`
- Custom **sorting** với comparators
- **Lifetime annotations** trong function signatures
- Kết hợp nhiều tiêu chí lọc với logic AND/OR

**Tiếp theo:** Module 7 - Statistics để tính toán và hiển thị thống kê
