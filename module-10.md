# Module 10: Undo/Redo System

## Mục tiêu
Implement hệ thống hoàn tác (undo) và làm lại (redo) cho các thao tác CRUD.

## Điều kiện tiên quyết
- Hoàn thành Module 1-9

## Kiến thức Rust cần nắm

### 10.1 Command Pattern
Command pattern encapsulates actions thành objects, cho phép undo/redo.

```rust
trait Command {
    fn execute(&mut self, state: &mut State);
    fn undo(&mut self, state: &mut State);
}
```

### 10.2 VecDeque - Double-ended Queue
```rust
use std::collections::VecDeque;

let mut deque: VecDeque<i32> = VecDeque::new();

// Thêm/xóa đầu
deque.push_front(1);
deque.pop_front();

// Thêm/xóa cuối
deque.push_back(2);
deque.pop_back();

// Giới hạn kích thước
const MAX_SIZE: usize = 50;
while deque.len() > MAX_SIZE {
    deque.pop_front();  // Xóa phần tử cũ nhất
}
```

### 10.3 Box<dyn Trait> - Trait Objects
```rust
trait Action {
    fn execute(&self);
}

// Box<dyn Action> cho phép lưu nhiều types implement Action
let actions: Vec<Box<dyn Action>> = vec![
    Box::new(AddAction { ... }),
    Box::new(DeleteAction { ... }),
];
```

### 10.4 mem::replace
```rust
use std::mem;

let mut value = String::from("old");
let old_value = mem::replace(&mut value, String::from("new"));
// old_value = "old", value = "new"
```

---

## Thực hành từng bước

### Bước 1: Tạo file history.rs

**Tạo file mới:** `src/history.rs`

```rust
use std::collections::VecDeque;
use crate::task::Task;

/// Kích thước tối đa của history
const MAX_HISTORY_SIZE: usize = 50;

/// Enum định nghĩa các loại action có thể undo/redo
#[derive(Debug, Clone)]
pub enum Action {
    /// Task được thêm mới
    Add {
        task: Task,
    },

    /// Task bị xóa
    Delete {
        task: Task,
    },

    /// Task được cập nhật
    Update {
        id: u32,
        old_task: Task,
        new_task: Task,
    },

    /// Toggle trạng thái completed
    ToggleComplete {
        id: u32,
        old_state: bool,
    },

    /// Thay đổi priority
    SetPriority {
        id: u32,
        old_priority: crate::task::Priority,
        new_priority: crate::task::Priority,
    },

    /// Thêm tag
    AddTag {
        id: u32,
        tag: String,
    },

    /// Xóa tag
    RemoveTag {
        id: u32,
        tag: String,
    },
}

impl Action {
    /// Mô tả action để hiển thị cho user
    pub fn description(&self) -> String {
        match self {
            Action::Add { task } => format!("Thêm task: {}", task.title),
            Action::Delete { task } => format!("Xóa task: {}", task.title),
            Action::Update { id, .. } => format!("Cập nhật task #{}", id),
            Action::ToggleComplete { id, old_state } => {
                if *old_state {
                    format!("Bỏ đánh dấu hoàn thành task #{}", id)
                } else {
                    format!("Đánh dấu hoàn thành task #{}", id)
                }
            }
            Action::SetPriority { id, new_priority, .. } => {
                format!("Đặt priority {} cho task #{}", new_priority.as_str(), id)
            }
            Action::AddTag { id, tag } => format!("Thêm tag '{}' vào task #{}", tag, id),
            Action::RemoveTag { id, tag } => format!("Xóa tag '{}' khỏi task #{}", tag, id),
        }
    }
}

/// Struct quản lý undo/redo history
#[derive(Debug, Clone, Default)]
pub struct History {
    /// Stack cho undo
    undo_stack: VecDeque<Action>,

    /// Stack cho redo
    redo_stack: VecDeque<Action>,
}

impl History {
    /// Tạo history mới
    pub fn new() -> Self {
        History {
            undo_stack: VecDeque::new(),
            redo_stack: VecDeque::new(),
        }
    }

    /// Ghi nhận action mới
    pub fn push(&mut self, action: Action) {
        self.undo_stack.push_back(action);

        // Clear redo stack khi có action mới
        self.redo_stack.clear();

        // Giới hạn kích thước
        while self.undo_stack.len() > MAX_HISTORY_SIZE {
            self.undo_stack.pop_front();
        }
    }

    /// Lấy action để undo
    pub fn undo(&mut self) -> Option<Action> {
        if let Some(action) = self.undo_stack.pop_back() {
            self.redo_stack.push_back(action.clone());
            Some(action)
        } else {
            None
        }
    }

    /// Lấy action để redo
    pub fn redo(&mut self) -> Option<Action> {
        if let Some(action) = self.redo_stack.pop_back() {
            self.undo_stack.push_back(action.clone());
            Some(action)
        } else {
            None
        }
    }

    /// Kiểm tra có thể undo không
    pub fn can_undo(&self) -> bool {
        !self.undo_stack.is_empty()
    }

    /// Kiểm tra có thể redo không
    pub fn can_redo(&self) -> bool {
        !self.redo_stack.is_empty()
    }

    /// Số lượng actions có thể undo
    pub fn undo_count(&self) -> usize {
        self.undo_stack.len()
    }

    /// Số lượng actions có thể redo
    pub fn redo_count(&self) -> usize {
        self.redo_stack.len()
    }

    /// Xem action tiếp theo sẽ được undo (không xóa)
    pub fn peek_undo(&self) -> Option<&Action> {
        self.undo_stack.back()
    }

    /// Xem action tiếp theo sẽ được redo (không xóa)
    pub fn peek_redo(&self) -> Option<&Action> {
        self.redo_stack.back()
    }

    /// Xóa toàn bộ history
    pub fn clear(&mut self) {
        self.undo_stack.clear();
        self.redo_stack.clear();
    }

    /// Lấy danh sách actions trong undo stack (để debug/display)
    pub fn undo_history(&self) -> Vec<&Action> {
        self.undo_stack.iter().rev().collect()
    }
}
```

---

### Bước 2: Cập nhật TaskManager để tích hợp History

**Sửa file:** `src/task_manager.rs`

```rust
use crate::history::{History, Action};

pub struct TaskManager {
    tasks: HashMap<u32, Task>,
    next_id: u32,
    data_file: String,
    /// History cho undo/redo
    history: History,
}

impl TaskManager {
    pub fn new() -> Self {
        TaskManager {
            tasks: HashMap::new(),
            next_id: 1,
            data_file: String::from("tasks.json"),
            history: History::new(),
        }
    }

    pub fn with_file(data_file: String) -> Self {
        TaskManager {
            tasks: HashMap::new(),
            next_id: 1,
            data_file,
            history: History::new(),
        }
    }

    // ===== HISTORY METHODS =====

    /// Trả về reference đến history
    pub fn history(&self) -> &History {
        &self.history
    }

    /// Trả về mutable reference đến history
    pub fn history_mut(&mut self) -> &mut History {
        &mut self.history
    }

    /// Kiểm tra có thể undo không
    pub fn can_undo(&self) -> bool {
        self.history.can_undo()
    }

    /// Kiểm tra có thể redo không
    pub fn can_redo(&self) -> bool {
        self.history.can_redo()
    }

    // ===== CRUD WITH HISTORY =====

    /// Thêm task và ghi vào history
    pub fn add_task_with_history(&mut self, title: String, description: String) -> TaskResult<u32> {
        let id = self.add_task(title, description)?;

        // Clone task để lưu vào history
        if let Some(task) = self.tasks.get(&id) {
            self.history.push(Action::Add { task: task.clone() });
        }

        Ok(id)
    }

    /// Xóa task và ghi vào history
    pub fn delete_task_with_history(&mut self, id: u32) -> TaskResult<Task> {
        // Lấy task trước khi xóa
        let task = self.tasks.get(&id)
            .ok_or(TaskError::TaskNotFound(id))?
            .clone();

        self.tasks.remove(&id);
        self.history.push(Action::Delete { task: task.clone() });

        Ok(task)
    }

    /// Toggle complete và ghi vào history
    pub fn toggle_complete_with_history(&mut self, id: u32) -> TaskResult<bool> {
        let task = self.tasks.get(&id)
            .ok_or(TaskError::TaskNotFound(id))?;
        let old_state = task.completed;

        let task = self.tasks.get_mut(&id).unwrap();
        task.completed = !task.completed;
        let new_state = task.completed;

        self.history.push(Action::ToggleComplete { id, old_state });

        Ok(new_state)
    }

    /// Update task và ghi vào history
    pub fn update_task_with_history(
        &mut self,
        id: u32,
        title: Option<String>,
        description: Option<String>,
    ) -> TaskResult<()> {
        let old_task = self.tasks.get(&id)
            .ok_or(TaskError::TaskNotFound(id))?
            .clone();

        self.update_task(id, title, description)?;

        let new_task = self.tasks.get(&id).unwrap().clone();

        self.history.push(Action::Update { id, old_task, new_task });

        Ok(())
    }

    /// Set priority và ghi vào history
    pub fn set_priority_with_history(&mut self, id: u32, priority: Priority) -> TaskResult<()> {
        let task = self.tasks.get(&id)
            .ok_or(TaskError::TaskNotFound(id))?;
        let old_priority = task.priority;

        let task = self.tasks.get_mut(&id).unwrap();
        task.priority = priority;

        self.history.push(Action::SetPriority {
            id,
            old_priority,
            new_priority: priority,
        });

        Ok(())
    }

    /// Add tag và ghi vào history
    pub fn add_tag_with_history(&mut self, id: u32, tag: String) -> TaskResult<()> {
        self.add_tag(id, tag.clone())?;
        self.history.push(Action::AddTag { id, tag });
        Ok(())
    }

    /// Remove tag và ghi vào history
    pub fn remove_tag_with_history(&mut self, id: u32, tag: String) -> TaskResult<()> {
        self.remove_tag(id, &tag)?;
        self.history.push(Action::RemoveTag { id, tag });
        Ok(())
    }

    // ===== UNDO/REDO EXECUTION =====

    /// Thực hiện undo
    pub fn undo(&mut self) -> TaskResult<Option<String>> {
        let action = match self.history.undo() {
            Some(a) => a,
            None => return Ok(None),
        };

        let description = action.description();

        match action {
            Action::Add { task } => {
                // Undo add = delete
                self.tasks.remove(&task.id);
            }
            Action::Delete { task } => {
                // Undo delete = add back
                let id = task.id;
                self.tasks.insert(id, task);
                // Cập nhật next_id nếu cần
                if id >= self.next_id {
                    self.next_id = id + 1;
                }
            }
            Action::Update { id, old_task, .. } => {
                // Undo update = restore old state
                self.tasks.insert(id, old_task);
            }
            Action::ToggleComplete { id, old_state } => {
                // Undo toggle = restore old state
                if let Some(task) = self.tasks.get_mut(&id) {
                    task.completed = old_state;
                }
            }
            Action::SetPriority { id, old_priority, .. } => {
                if let Some(task) = self.tasks.get_mut(&id) {
                    task.priority = old_priority;
                }
            }
            Action::AddTag { id, tag } => {
                // Undo add tag = remove tag
                if let Some(task) = self.tasks.get_mut(&id) {
                    task.remove_tag(&tag);
                }
            }
            Action::RemoveTag { id, tag } => {
                // Undo remove tag = add tag back
                if let Some(task) = self.tasks.get_mut(&id) {
                    task.add_tag(tag);
                }
            }
        }

        Ok(Some(description))
    }

    /// Thực hiện redo
    pub fn redo(&mut self) -> TaskResult<Option<String>> {
        let action = match self.history.redo() {
            Some(a) => a,
            None => return Ok(None),
        };

        let description = action.description();

        match action {
            Action::Add { task } => {
                // Redo add = add again
                let id = task.id;
                self.tasks.insert(id, task);
                if id >= self.next_id {
                    self.next_id = id + 1;
                }
            }
            Action::Delete { task } => {
                // Redo delete = delete again
                self.tasks.remove(&task.id);
            }
            Action::Update { id, new_task, .. } => {
                // Redo update = apply new state
                self.tasks.insert(id, new_task);
            }
            Action::ToggleComplete { id, old_state } => {
                // Redo toggle = apply opposite of old state
                if let Some(task) = self.tasks.get_mut(&id) {
                    task.completed = !old_state;
                }
            }
            Action::SetPriority { id, new_priority, .. } => {
                if let Some(task) = self.tasks.get_mut(&id) {
                    task.priority = new_priority;
                }
            }
            Action::AddTag { id, tag } => {
                if let Some(task) = self.tasks.get_mut(&id) {
                    task.add_tag(tag);
                }
            }
            Action::RemoveTag { id, tag } => {
                if let Some(task) = self.tasks.get_mut(&id) {
                    task.remove_tag(&tag);
                }
            }
        }

        Ok(Some(description))
    }
}
```

---

### Bước 3: Cập nhật CLI

**Sửa file:** `src/cli.rs`

```rust
#[derive(Subcommand)]
pub enum Commands {
    // ... (giữ nguyên các commands khác)

    /// Hoàn tác thao tác trước
    Undo,

    /// Làm lại thao tác đã hoàn tác
    Redo,

    /// Hiển thị lịch sử thao tác
    History {
        /// Số lượng actions hiển thị (default: 10)
        #[arg(short, long, default_value = "10")]
        limit: usize,
    },
}
```

---

### Bước 4: Cập nhật main.rs

**Sửa file:** `src/main.rs`

```rust
mod history;

fn execute_command(manager: &mut TaskManager, command: Commands, config: &Config) -> TaskResult<()> {
    match command {
        // ... (cập nhật các commands để sử dụng *_with_history methods)

        Commands::Add { title, description, priority, tags } => {
            let priority_enum = Priority::from_str(&priority)
                .ok_or_else(|| TaskError::InvalidPriority(priority.clone()))?;

            let id = manager.add_task_with_priority(title.clone(), description, priority_enum)?;

            // Record to history
            if let Some(task) = manager.get_task(id) {
                manager.history_mut().push(Action::Add { task: task.clone() });
            }

            // Add tags
            for tag in tags {
                manager.add_tag_with_history(id, tag)?;
            }

            if config.general.auto_save {
                manager.save_to_file()?;
            }

            display::print_success(&format!("Đã tạo task '{}' với ID: {}", title, id));
        }

        Commands::Delete { id } => {
            let task = manager.delete_task_with_history(id)?;

            if config.general.auto_save {
                manager.save_to_file()?;
            }

            display::print_success(&format!("Đã xóa task: {}", task.title));
        }

        Commands::Complete { id } => {
            let status = manager.toggle_complete_with_history(id)?;

            if config.general.auto_save {
                manager.save_to_file()?;
            }

            if status {
                display::print_success(&format!("Đã đánh dấu task {} hoàn thành!", id));
            } else {
                display::print_success(&format!("Đã bỏ đánh dấu hoàn thành cho task {}!", id));
            }
        }

        // ===== UNDO =====
        Commands::Undo => {
            if !manager.can_undo() {
                display::print_info("Không có gì để undo");
                return Ok(());
            }

            // Peek để hiển thị trước
            if let Some(action) = manager.history().peek_undo() {
                display::print_info(&format!("Undo: {}", action.description()));
            }

            match manager.undo()? {
                Some(desc) => {
                    if config.general.auto_save {
                        manager.save_to_file()?;
                    }
                    display::print_success(&format!("Đã undo: {}", desc));
                }
                None => {
                    display::print_info("Không có gì để undo");
                }
            }
        }

        // ===== REDO =====
        Commands::Redo => {
            if !manager.can_redo() {
                display::print_info("Không có gì để redo");
                return Ok(());
            }

            if let Some(action) = manager.history().peek_redo() {
                display::print_info(&format!("Redo: {}", action.description()));
            }

            match manager.redo()? {
                Some(desc) => {
                    if config.general.auto_save {
                        manager.save_to_file()?;
                    }
                    display::print_success(&format!("Đã redo: {}", desc));
                }
                None => {
                    display::print_info("Không có gì để redo");
                }
            }
        }

        // ===== HISTORY =====
        Commands::History { limit } => {
            let history = manager.history().undo_history();

            if history.is_empty() {
                display::print_info("Chưa có lịch sử thao tác");
                return Ok(());
            }

            println!("\n📜 LỊCH SỬ THAO TÁC (mới nhất trước):");
            println!("━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━");

            for (i, action) in history.iter().take(limit).enumerate() {
                println!("  {}. {}", i + 1, action.description());
            }

            println!("━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━");
            println!("Có thể undo: {} | Có thể redo: {}",
                manager.history().undo_count(),
                manager.history().redo_count()
            );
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

# Thêm một số tasks
cargo run -- add -t "Task 1"
cargo run -- add -t "Task 2"
cargo run -- add -t "Task 3"

# Xóa task 2
cargo run -- delete 2

# Undo xóa
cargo run -- undo
# Output: Đã undo: Xóa task: Task 2

# Redo xóa
cargo run -- redo
# Output: Đã redo: Xóa task: Task 2

# Xem history
cargo run -- history

# Toggle và undo
cargo run -- complete 1
cargo run -- undo
```

---

## Cấu trúc thư mục sau Module 10

```
todo/
├── Cargo.toml
├── tasks.json
├── src/
│   ├── main.rs
│   ├── task.rs
│   ├── task_manager.rs  # Thêm history integration
│   ├── cli.rs           # Thêm undo, redo, history commands
│   ├── display.rs
│   ├── interactive.rs
│   ├── error.rs
│   ├── filter.rs
│   ├── statistics.rs
│   ├── export.rs
│   ├── import.rs
│   ├── config.rs
│   └── history.rs       # NEW: Undo/Redo system
```

---

## Bài tập tự thực hành

1. Persist history vào file riêng
2. Implement batch undo (undo nhiều actions cùng lúc)
3. Thêm timestamps cho mỗi action
4. Implement undo với confirmation cho destructive actions

---

## Tổng kết Module 10

Bạn đã học được:
- **Command Pattern** để encapsulate actions
- Sử dụng **VecDeque** cho double-ended operations
- Clone và restore state cho undo
- Pattern: History tracking với bounded stack
- Separating action recording và execution

**Tiếp theo:** Module 11 - Reminders để thông báo tasks sắp đến hạn
