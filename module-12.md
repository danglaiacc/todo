# Module 12: Task Templates

## Mục tiêu
Tạo templates cho các loại tasks thường dùng, giúp tạo task nhanh hơn.

## Điều kiện tiên quyết
- Hoàn thành Module 1-11

## Kiến thức Rust cần nắm

### 12.1 Static Data
```rust
// Constant array của structs
const DEFAULT_TEMPLATES: &[Template] = &[
    Template { name: "bug", ... },
    Template { name: "feature", ... },
];

// Hoặc dùng lazy_static cho complex data
use once_cell::sync::Lazy;

static TEMPLATES: Lazy<Vec<Template>> = Lazy::new(|| {
    vec![
        Template::new("bug", ...),
        Template::new("feature", ...),
    ]
});
```

### 12.2 String Interpolation
```rust
fn apply_template(template: &str, values: &HashMap<&str, &str>) -> String {
    let mut result = template.to_string();
    for (key, value) in values {
        result = result.replace(&format!("{{{}}}", key), value);
    }
    result
}

// Usage
let template = "Bug: {title} - {description}";
let result = apply_template(template, &[
    ("title", "Login error"),
    ("description", "Cannot login"),
].into_iter().collect());
```

---

## Thực hành từng bước

### Bước 1: Tạo file template.rs

**Tạo file mới:** `src/template.rs`

```rust
use serde::{Deserialize, Serialize};
use std::collections::HashMap;
use std::fs;
use std::path::PathBuf;
use crate::task::{Task, Priority};
use crate::error::{TaskError, TaskResult};

/// File lưu templates
const TEMPLATES_FILE: &str = "templates.json";

/// Struct định nghĩa một template
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Template {
    /// Tên unique của template
    pub name: String,

    /// Title prefix hoặc template
    pub title: String,

    /// Description template
    pub description: String,

    /// Priority mặc định
    pub priority: Priority,

    /// Tags mặc định
    pub tags: Vec<String>,
}

impl Template {
    /// Tạo template mới
    pub fn new(
        name: &str,
        title: &str,
        description: &str,
        priority: Priority,
        tags: Vec<String>,
    ) -> Self {
        Template {
            name: name.to_string(),
            title: title.to_string(),
            description: description.to_string(),
            priority,
            tags,
        }
    }

    /// Tạo Task từ template
    pub fn create_task(&self, id: u32, custom_title: Option<&str>) -> Task {
        let title = if let Some(t) = custom_title {
            if self.title.ends_with(": ") || self.title.ends_with("- ") {
                format!("{}{}", self.title, t)
            } else if self.title.is_empty() {
                t.to_string()
            } else {
                format!("{} {}", self.title, t)
            }
        } else {
            self.title.clone()
        };

        Task::new(id, title, self.description.clone())
            .with_priority(self.priority)
            .with_tags(self.tags.clone())
    }
}

/// Manager quản lý templates
#[derive(Debug, Clone, Default)]
pub struct TemplateManager {
    templates: HashMap<String, Template>,
    file_path: String,
}

impl TemplateManager {
    /// Tạo manager mới với templates mặc định
    pub fn new() -> Self {
        let mut manager = TemplateManager {
            templates: HashMap::new(),
            file_path: TEMPLATES_FILE.to_string(),
        };

        // Thêm default templates
        manager.add_default_templates();
        manager
    }

    /// Thêm các templates mặc định
    fn add_default_templates(&mut self) {
        let defaults = vec![
            Template::new(
                "bug",
                "Fix: ",
                "Bug description:\n\nSteps to reproduce:\n1.\n2.\n3.\n\nExpected behavior:\n\nActual behavior:",
                Priority::High,
                vec!["bug".into(), "fix".into()],
            ),
            Template::new(
                "feature",
                "Feature: ",
                "Description:\n\nAcceptance criteria:\n- [ ]\n- [ ]\n- [ ]",
                Priority::Medium,
                vec!["feature".into(), "enhancement".into()],
            ),
            Template::new(
                "meeting",
                "Meeting: ",
                "Agenda:\n1.\n2.\n3.\n\nAttendees:\n\nAction items:",
                Priority::Medium,
                vec!["meeting".into()],
            ),
            Template::new(
                "review",
                "Review: ",
                "Review checklist:\n- [ ] Code quality\n- [ ] Tests\n- [ ] Documentation",
                Priority::Medium,
                vec!["review".into()],
            ),
            Template::new(
                "urgent",
                "[URGENT] ",
                "Priority issue that needs immediate attention.",
                Priority::Urgent,
                vec!["urgent".into(), "priority".into()],
            ),
            Template::new(
                "todo",
                "",
                "",
                Priority::Medium,
                vec![],
            ),
        ];

        for template in defaults {
            self.templates.insert(template.name.clone(), template);
        }
    }

    /// Lấy template path
    fn get_templates_path() -> PathBuf {
        if let Some(config_dir) = dirs::config_dir() {
            let app_dir = config_dir.join("todo-cli");
            let _ = fs::create_dir_all(&app_dir);
            app_dir.join(TEMPLATES_FILE)
        } else {
            PathBuf::from(TEMPLATES_FILE)
        }
    }

    /// Load templates từ file
    pub fn load() -> TaskResult<Self> {
        let path = Self::get_templates_path();

        let mut manager = TemplateManager::new();

        if !path.exists() {
            // File không tồn tại -> save defaults và return
            manager.save()?;
            return Ok(manager);
        }

        let content = fs::read_to_string(&path)?;

        if content.trim().is_empty() {
            return Ok(manager);
        }

        let custom_templates: Vec<Template> = serde_json::from_str(&content)
            .map_err(|e| TaskError::DataCorruption(format!("Templates parse error: {}", e)))?;

        // Thêm custom templates (có thể override defaults)
        for template in custom_templates {
            manager.templates.insert(template.name.clone(), template);
        }

        Ok(manager)
    }

    /// Save templates vào file
    pub fn save(&self) -> TaskResult<()> {
        let path = Self::get_templates_path();

        // Chỉ save những templates không phải defaults
        let templates: Vec<&Template> = self.templates.values().collect();

        let content = serde_json::to_string_pretty(&templates)?;
        fs::write(&path, content)?;

        Ok(())
    }

    /// Lấy template theo tên
    pub fn get(&self, name: &str) -> Option<&Template> {
        self.templates.get(name)
    }

    /// Lấy tất cả templates
    pub fn list(&self) -> Vec<&Template> {
        let mut templates: Vec<_> = self.templates.values().collect();
        templates.sort_by_key(|t| &t.name);
        templates
    }

    /// Thêm template mới
    pub fn add(&mut self, template: Template) -> TaskResult<()> {
        if template.name.is_empty() {
            return Err(TaskError::InvalidTag("Template name không được rỗng".into()));
        }

        self.templates.insert(template.name.clone(), template);
        self.save()?;
        Ok(())
    }

    /// Xóa template
    pub fn remove(&mut self, name: &str) -> TaskResult<Template> {
        self.templates.remove(name)
            .ok_or_else(|| TaskError::DataCorruption(format!("Template '{}' không tồn tại", name)))
            .and_then(|t| {
                self.save()?;
                Ok(t)
            })
    }

    /// Kiểm tra template có tồn tại không
    pub fn exists(&self, name: &str) -> bool {
        self.templates.contains_key(name)
    }
}

/// Hiển thị danh sách templates
pub fn print_templates(templates: &[&Template]) {
    println!("\n📋 TASK TEMPLATES");
    println!("━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━");

    for template in templates {
        println!("\n  📌 {} ({})", template.name, template.priority.as_str());
        println!("     Title: \"{}\"", template.title);
        if !template.description.is_empty() {
            let desc_preview = template.description.lines().next().unwrap_or("");
            if desc_preview.len() > 40 {
                println!("     Desc: \"{}...\"", &desc_preview[..40]);
            } else {
                println!("     Desc: \"{}\"", desc_preview);
            }
        }
        if !template.tags.is_empty() {
            println!("     Tags: {}", template.tags.join(", "));
        }
    }

    println!("\n━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━");
    println!("Usage: todo add-from-template <template-name> \"Title\"");
    println!();
}
```

---

### Bước 2: Cập nhật CLI

**Sửa file:** `src/cli.rs`

```rust
#[derive(Subcommand)]
pub enum Commands {
    // ... (giữ nguyên các commands khác)

    /// Tạo task từ template
    #[command(name = "new")]
    NewFromTemplate {
        /// Tên template
        template: String,

        /// Title cho task (sẽ được nối với title của template)
        title: String,

        /// Override description
        #[arg(short, long)]
        description: Option<String>,
    },

    /// Quản lý templates
    Template {
        #[command(subcommand)]
        action: TemplateAction,
    },
}

#[derive(Subcommand)]
pub enum TemplateAction {
    /// Liệt kê templates
    List,

    /// Hiển thị chi tiết template
    Show {
        /// Tên template
        name: String,
    },

    /// Tạo template mới
    Create {
        /// Tên template
        name: String,

        /// Title prefix
        #[arg(short, long, default_value = "")]
        title: String,

        /// Description template
        #[arg(short, long, default_value = "")]
        description: String,

        /// Priority: low, medium, high, urgent
        #[arg(short, long, default_value = "medium")]
        priority: String,

        /// Tags
        #[arg(short = 'g', long = "tag")]
        tags: Vec<String>,
    },

    /// Xóa template
    Delete {
        /// Tên template
        name: String,
    },
}
```

---

### Bước 3: Cập nhật main.rs

**Sửa file:** `src/main.rs`

```rust
mod template;

use template::{TemplateManager, Template, print_templates};

fn main() {
    // ... load config, manager ...

    // Load templates
    let mut template_manager = match TemplateManager::load() {
        Ok(tm) => tm,
        Err(e) => {
            display::print_error(&format!("Lỗi load templates: {}", e));
            TemplateManager::new()
        }
    };

    // Handle commands...
}

fn execute_command(
    manager: &mut TaskManager,
    template_manager: &mut TemplateManager,
    command: Commands,
    config: &Config
) -> TaskResult<()> {
    match command {
        // ... (giữ nguyên các commands khác)

        Commands::NewFromTemplate { template, title, description } => {
            let tmpl = template_manager.get(&template)
                .ok_or_else(|| TaskError::DataCorruption(
                    format!("Template '{}' không tồn tại. Dùng 'todo template list' để xem danh sách.", template)
                ))?;

            // Tạo task từ template
            let id = manager.next_id;
            let mut task = tmpl.create_task(id, Some(&title));

            // Override description nếu có
            if let Some(desc) = description {
                task.description = desc;
            }

            manager.tasks.insert(id, task.clone());
            manager.next_id += 1;

            // Record history
            manager.history_mut().push(crate::history::Action::Add { task: task.clone() });

            if config.general.auto_save {
                manager.save_to_file()?;
            }

            display::print_success(&format!(
                "Đã tạo task '{}' (ID: {}) từ template '{}'",
                task.title, id, template
            ));
        }

        Commands::Template { action } => {
            handle_template_command(template_manager, action)?;
        }

        // ...
    }

    Ok(())
}

fn handle_template_command(
    template_manager: &mut TemplateManager,
    action: TemplateAction
) -> TaskResult<()> {
    match action {
        TemplateAction::List => {
            let templates = template_manager.list();
            print_templates(&templates);
        }

        TemplateAction::Show { name } => {
            match template_manager.get(&name) {
                Some(tmpl) => {
                    println!("\n📌 Template: {}", tmpl.name);
                    println!("━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━");
                    println!("Title prefix: \"{}\"", tmpl.title);
                    println!("Priority: {} {}", tmpl.priority.emoji(), tmpl.priority.as_str());
                    println!("Tags: {:?}", tmpl.tags);
                    println!("\nDescription:\n{}", tmpl.description);
                    println!("━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n");
                }
                None => {
                    display::print_error(&format!("Template '{}' không tồn tại", name));
                }
            }
        }

        TemplateAction::Create { name, title, description, priority, tags } => {
            if template_manager.exists(&name) {
                display::print_error(&format!("Template '{}' đã tồn tại", name));
                return Ok(());
            }

            let priority = Priority::from_str(&priority).unwrap_or(Priority::Medium);

            let template = Template::new(&name, &title, &description, priority, tags);
            template_manager.add(template)?;

            display::print_success(&format!("Đã tạo template '{}'", name));
        }

        TemplateAction::Delete { name } => {
            template_manager.remove(&name)?;
            display::print_success(&format!("Đã xóa template '{}'", name));
        }
    }

    Ok(())
}
```

---

### Bước 4: Chạy thử

```bash
cargo build

# Xem danh sách templates
cargo run -- template list

# Xem chi tiết template
cargo run -- template show bug

# Tạo task từ template
cargo run -- new bug "Login button not working"
cargo run -- new feature "Dark mode support"
cargo run -- new meeting "Sprint planning"

# Tạo template mới
cargo run -- template create daily-standup -t "Standup: " -d "Yesterday:\n\nToday:\n\nBlockers:" -g standup -g daily

# Xóa template
cargo run -- template delete daily-standup
```

---

## Cấu trúc thư mục sau Module 12

```
todo/
├── src/
│   ├── main.rs
│   ├── task.rs
│   ├── ...
│   └── template.rs      # NEW: Template system
```

---

## Bài tập tự thực hành

1. Thêm variables trong template ({{date}}, {{user}})
2. Implement template inheritance
3. Export/Import templates
4. Template với due date tự động (+1d, +1w)

---

## Tổng kết Module 12

Bạn đã học được:
- Quản lý **static/default data**
- **Template pattern** để tái sử dụng
- Nested subcommands trong Clap
- File-based storage cho custom data

**Tiếp theo:** Module 13 - Testing (Module cuối cùng!)
