# Module 9: Configuration

## Mục tiêu
Quản lý cấu hình ứng dụng với file TOML, cho phép người dùng tùy chỉnh behavior.

## Điều kiện tiên quyết
- Hoàn thành Module 1-8

## Kiến thức Rust cần nắm

### 9.1 TOML Format
TOML (Tom's Obvious Minimal Language) là format config phổ biến trong Rust ecosystem.

```toml
# Comment
[section]
key = "value"
number = 42
boolean = true
array = ["a", "b", "c"]

[nested.section]
key = "nested value"
```

### 9.2 toml Crate
```rust
use serde::{Deserialize, Serialize};

#[derive(Deserialize, Serialize)]
struct Config {
    general: GeneralConfig,
    display: DisplayConfig,
}

#[derive(Deserialize, Serialize)]
struct GeneralConfig {
    auto_save: bool,
}

// Deserialize
let config: Config = toml::from_str(&toml_string)?;

// Serialize
let toml_string = toml::to_string_pretty(&config)?;
```

### 9.3 Default Values với Serde
```rust
use serde::{Deserialize, Serialize};

fn default_true() -> bool { true }
fn default_priority() -> String { "medium".into() }

#[derive(Deserialize, Serialize)]
struct Config {
    #[serde(default = "default_true")]
    auto_save: bool,

    #[serde(default = "default_priority")]
    default_priority: String,

    #[serde(default)]  // Uses Default trait
    show_icons: bool,
}
```

### 9.4 dirs Crate - User Directories
```rust
use dirs;

// Lấy config directory theo platform
let config_dir = dirs::config_dir();  // ~/.config trên Linux

// Lấy home directory
let home = dirs::home_dir();
```

---

## Thực hành từng bước

### Bước 1: Thêm dependency toml

**Sửa file:** `Cargo.toml`

```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
chrono = { version = "0.4", features = ["serde"] }
clap = { version = "4.4", features = ["derive"] }
toml = "0.8"
dirs = "5.0"
```

---

### Bước 2: Tạo file config.rs

**Tạo file mới:** `src/config.rs`

```rust
use serde::{Deserialize, Serialize};
use std::fs;
use std::path::PathBuf;
use crate::error::{TaskError, TaskResult};
use crate::task::Priority;

/// Config file name
const CONFIG_FILE: &str = "todo_config.toml";

/// Default functions cho serde
fn default_true() -> bool { true }
fn default_false() -> bool { false }
fn default_date_format() -> String { "%Y-%m-%d %H:%M".into() }
fn default_theme() -> String { "default".into() }
fn default_priority() -> String { "medium".into() }
fn default_data_file() -> String { "tasks.json".into() }

/// General settings
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct GeneralConfig {
    /// Tự động lưu sau mỗi thao tác
    #[serde(default = "default_true")]
    pub auto_save: bool,

    /// Hiển thị ID trong list
    #[serde(default = "default_true")]
    pub show_ids: bool,

    /// Format hiển thị ngày
    #[serde(default = "default_date_format")]
    pub date_format: String,

    /// Đường dẫn file data
    #[serde(default = "default_data_file")]
    pub data_file: String,
}

impl Default for GeneralConfig {
    fn default() -> Self {
        GeneralConfig {
            auto_save: true,
            show_ids: true,
            date_format: default_date_format(),
            data_file: default_data_file(),
        }
    }
}

/// Display settings
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct DisplayConfig {
    /// Theme: default, minimal, colorful
    #[serde(default = "default_theme")]
    pub theme: String,

    /// Hiển thị emoji icons
    #[serde(default = "default_true")]
    pub show_icons: bool,

    /// Chế độ compact (không hiển thị description)
    #[serde(default = "default_false")]
    pub compact_mode: bool,

    /// Hiển thị tags inline
    #[serde(default = "default_true")]
    pub show_tags: bool,

    /// Hiển thị due dates
    #[serde(default = "default_true")]
    pub show_due_dates: bool,
}

impl Default for DisplayConfig {
    fn default() -> Self {
        DisplayConfig {
            theme: default_theme(),
            show_icons: true,
            compact_mode: false,
            show_tags: true,
            show_due_dates: true,
        }
    }
}

/// Default values cho tasks mới
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct DefaultsConfig {
    /// Priority mặc định
    #[serde(default = "default_priority")]
    pub priority: String,

    /// Tags mặc định
    #[serde(default)]
    pub tags: Vec<String>,
}

impl Default for DefaultsConfig {
    fn default() -> Self {
        DefaultsConfig {
            priority: default_priority(),
            tags: Vec::new(),
        }
    }
}

/// Main config struct
#[derive(Debug, Clone, Serialize, Deserialize, Default)]
pub struct Config {
    #[serde(default)]
    pub general: GeneralConfig,

    #[serde(default)]
    pub display: DisplayConfig,

    #[serde(default)]
    pub defaults: DefaultsConfig,
}

impl Config {
    /// Tạo config mới với giá trị mặc định
    pub fn new() -> Self {
        Config::default()
    }

    /// Lấy đường dẫn file config
    pub fn config_path() -> PathBuf {
        // Thử config directory trước
        if let Some(config_dir) = dirs::config_dir() {
            let app_config_dir = config_dir.join("todo-cli");
            // Tạo directory nếu chưa có
            let _ = fs::create_dir_all(&app_config_dir);
            return app_config_dir.join(CONFIG_FILE);
        }

        // Fallback: current directory
        PathBuf::from(CONFIG_FILE)
    }

    /// Load config từ file
    pub fn load() -> TaskResult<Self> {
        let path = Self::config_path();

        if !path.exists() {
            // File không tồn tại -> trả về default và tạo file
            let config = Config::default();
            config.save()?;
            return Ok(config);
        }

        let content = fs::read_to_string(&path)
            .map_err(|e| TaskError::IoError(e))?;

        if content.trim().is_empty() {
            return Ok(Config::default());
        }

        let config: Config = toml::from_str(&content)
            .map_err(|e| TaskError::DataCorruption(format!("Config parse error: {}", e)))?;

        Ok(config)
    }

    /// Load từ path cụ thể
    pub fn load_from(path: &str) -> TaskResult<Self> {
        let content = fs::read_to_string(path)
            .map_err(|e| TaskError::IoError(e))?;

        let config: Config = toml::from_str(&content)
            .map_err(|e| TaskError::DataCorruption(format!("Config parse error: {}", e)))?;

        Ok(config)
    }

    /// Lưu config vào file
    pub fn save(&self) -> TaskResult<()> {
        let path = Self::config_path();

        // Đảm bảo parent directory tồn tại
        if let Some(parent) = path.parent() {
            fs::create_dir_all(parent)?;
        }

        let content = toml::to_string_pretty(self)
            .map_err(|e| TaskError::JsonError(format!("TOML serialize error: {}", e)))?;

        fs::write(&path, content)?;
        Ok(())
    }

    /// Lưu vào path cụ thể
    pub fn save_to(&self, path: &str) -> TaskResult<()> {
        let content = toml::to_string_pretty(self)
            .map_err(|e| TaskError::JsonError(format!("TOML serialize error: {}", e)))?;

        fs::write(path, content)?;
        Ok(())
    }

    /// Lấy default priority dưới dạng enum
    pub fn default_priority(&self) -> Priority {
        Priority::from_str(&self.defaults.priority).unwrap_or(Priority::Medium)
    }

    /// Lấy default tags
    pub fn default_tags(&self) -> Vec<String> {
        self.defaults.tags.clone()
    }

    /// Reset về default
    pub fn reset(&mut self) {
        *self = Config::default();
    }
}

/// Hiển thị config hiện tại
pub fn print_config(config: &Config) {
    println!("\n📋 CONFIGURATION");
    println!("━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━");
    println!("Config file: {}", Config::config_path().display());
    println!();

    println!("[general]");
    println!("  auto_save     = {}", config.general.auto_save);
    println!("  show_ids      = {}", config.general.show_ids);
    println!("  date_format   = \"{}\"", config.general.date_format);
    println!("  data_file     = \"{}\"", config.general.data_file);
    println!();

    println!("[display]");
    println!("  theme         = \"{}\"", config.display.theme);
    println!("  show_icons    = {}", config.display.show_icons);
    println!("  compact_mode  = {}", config.display.compact_mode);
    println!("  show_tags     = {}", config.display.show_tags);
    println!("  show_due_dates = {}", config.display.show_due_dates);
    println!();

    println!("[defaults]");
    println!("  priority      = \"{}\"", config.defaults.priority);
    println!("  tags          = {:?}", config.defaults.tags);
    println!("━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━\n");
}
```

---

### Bước 3: Cập nhật CLI

**Sửa file:** `src/cli.rs`

Thêm config commands:

```rust
#[derive(Subcommand)]
pub enum Commands {
    // ... (giữ nguyên các commands khác)

    /// Quản lý cấu hình
    Config {
        #[command(subcommand)]
        action: ConfigAction,
    },
}

#[derive(Subcommand)]
pub enum ConfigAction {
    /// Hiển thị config hiện tại
    Show,

    /// Đặt giá trị config
    Set {
        /// Key (ví dụ: general.auto_save, display.theme)
        key: String,

        /// Giá trị mới
        value: String,
    },

    /// Reset về mặc định
    Reset,

    /// Mở file config trong editor
    Edit,

    /// Hiển thị đường dẫn file config
    Path,
}
```

---

### Bước 4: Cập nhật main.rs

**Sửa file:** `src/main.rs`

```rust
mod config;

use config::{Config, print_config};

fn main() {
    let cli = Cli::parse();

    // Load config
    let config = match Config::load() {
        Ok(c) => c,
        Err(e) => {
            display::print_error(&format!("Lỗi load config: {}", e));
            display::print_info("Sử dụng config mặc định...");
            Config::new()
        }
    };

    // Load TaskManager với data_file từ config
    let mut manager = match TaskManager::load_from_file(config.general.data_file.clone()) {
        Ok(m) => m,
        Err(e) => {
            handle_load_error(e);
            TaskManager::with_file(config.general.data_file.clone())
        }
    };

    match cli.command {
        None => interactive::run(&mut manager, &config),
        Some(cmd) => handle_command(&mut manager, cmd, &config),
    }
}

fn handle_command(manager: &mut TaskManager, command: Commands, config: &Config) {
    if let Err(e) = execute_command(manager, command, config) {
        handle_error(e);
    }
}

fn execute_command(
    manager: &mut TaskManager,
    command: Commands,
    config: &Config
) -> Result<(), TaskError> {
    match command {
        // ... (giữ nguyên các commands khác)

        Commands::Config { action } => {
            handle_config_command(action, config)?;
        }

        // ... (giữ nguyên các commands khác)
    }

    Ok(())
}

fn handle_config_command(action: ConfigAction, current_config: &Config) -> TaskResult<()> {
    match action {
        ConfigAction::Show => {
            print_config(current_config);
        }

        ConfigAction::Set { key, value } => {
            let mut config = current_config.clone();

            // Parse key và set value
            let parts: Vec<&str> = key.split('.').collect();
            if parts.len() != 2 {
                display::print_error("Key format: section.key (ví dụ: general.auto_save)");
                return Ok(());
            }

            let (section, field) = (parts[0], parts[1]);

            match (section, field) {
                ("general", "auto_save") => {
                    config.general.auto_save = value.parse().unwrap_or(true);
                }
                ("general", "show_ids") => {
                    config.general.show_ids = value.parse().unwrap_or(true);
                }
                ("general", "date_format") => {
                    config.general.date_format = value;
                }
                ("general", "data_file") => {
                    config.general.data_file = value;
                }
                ("display", "theme") => {
                    config.display.theme = value;
                }
                ("display", "show_icons") => {
                    config.display.show_icons = value.parse().unwrap_or(true);
                }
                ("display", "compact_mode") => {
                    config.display.compact_mode = value.parse().unwrap_or(false);
                }
                ("display", "show_tags") => {
                    config.display.show_tags = value.parse().unwrap_or(true);
                }
                ("display", "show_due_dates") => {
                    config.display.show_due_dates = value.parse().unwrap_or(true);
                }
                ("defaults", "priority") => {
                    if Priority::from_str(&value).is_some() {
                        config.defaults.priority = value;
                    } else {
                        display::print_error("Priority không hợp lệ (low/medium/high/urgent)");
                        return Ok(());
                    }
                }
                _ => {
                    display::print_error(&format!("Unknown config key: {}", key));
                    return Ok(());
                }
            }

            config.save()?;
            display::print_success(&format!("Đã set {} = {}", key, value));
        }

        ConfigAction::Reset => {
            let config = Config::new();
            config.save()?;
            display::print_success("Đã reset config về mặc định");
        }

        ConfigAction::Edit => {
            let path = Config::config_path();
            display::print_info(&format!("Mở file: {}", path.display()));

            // Try to open with default editor
            #[cfg(target_os = "linux")]
            {
                let editor = std::env::var("EDITOR").unwrap_or_else(|_| "nano".into());
                let _ = std::process::Command::new(editor)
                    .arg(&path)
                    .status();
            }

            #[cfg(target_os = "macos")]
            {
                let _ = std::process::Command::new("open")
                    .arg("-t")
                    .arg(&path)
                    .status();
            }

            #[cfg(target_os = "windows")]
            {
                let _ = std::process::Command::new("notepad")
                    .arg(&path)
                    .status();
            }
        }

        ConfigAction::Path => {
            println!("{}", Config::config_path().display());
        }
    }

    Ok(())
}
```

---

### Bước 5: Cập nhật interactive.rs để sử dụng config

**Sửa file:** `src/interactive.rs`

```rust
use crate::config::Config;

pub fn run(manager: &mut TaskManager, config: &Config) {
    display::print_header("TASK MANAGER");

    // Hiển thị reminder nếu có tasks quá hạn
    let overdue = manager.get_overdue_tasks();
    if !overdue.is_empty() && config.display.show_icons {
        println!("⚠️  Bạn có {} task(s) quá hạn!\n", overdue.len());
    }

    loop {
        // ... menu loop với config
    }
}

// Sử dụng config.display.show_icons, config.display.compact_mode, etc.
```

---

### Bước 6: Chạy thử

```bash
cargo build

# Xem config
cargo run -- config show

# Set config value
cargo run -- config set general.auto_save true
cargo run -- config set display.theme minimal
cargo run -- config set defaults.priority high

# Reset config
cargo run -- config reset

# Xem path file config
cargo run -- config path

# Edit config
cargo run -- config edit
```

---

## Ví dụ file config

**File:** `~/.config/todo-cli/todo_config.toml`

```toml
[general]
auto_save = true
show_ids = true
date_format = "%Y-%m-%d %H:%M"
data_file = "tasks.json"

[display]
theme = "default"
show_icons = true
compact_mode = false
show_tags = true
show_due_dates = true

[defaults]
priority = "medium"
tags = []
```

---

## Cấu trúc thư mục sau Module 9

```
todo/
├── Cargo.toml
├── tasks.json
├── src/
│   ├── main.rs
│   ├── task.rs
│   ├── task_manager.rs
│   ├── cli.rs           # Thêm config commands
│   ├── display.rs
│   ├── interactive.rs   # Sử dụng config
│   ├── error.rs
│   ├── filter.rs
│   ├── statistics.rs
│   ├── export.rs
│   ├── import.rs
│   └── config.rs        # NEW: Configuration management
```

---

## Bài tập tự thực hành

1. Thêm config cho color scheme (ANSI colors)
2. Implement config validation (ví dụ: date_format phải valid)
3. Thêm `config list` để hiển thị tất cả keys có thể config
4. Implement config file backup trước khi save

---

## Tổng kết Module 9

Bạn đã học được:
- Làm việc với **TOML format** cho configuration
- Sử dụng `serde` **default values**
- **Platform-specific paths** với `dirs` crate
- Pattern: Centralized configuration
- Conditional compilation với `#[cfg(...)]`

**Tiếp theo:** Module 10 - Undo/Redo để hoàn tác và làm lại thao tác
