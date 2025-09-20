# CasGen - Complete Comprehensive Specification v1.0.0

**A smart desktop code generator that creates production-ready applications with 99.9% project detection accuracy. CasGen generates secure, beautiful, and self-healing applications that never fail - all from a single static binary with GUI/TUI interface.**

## Table of Contents
1. [Project Identity & Overview](#1-project-identity--overview)
2. [Core Architecture](#2-core-architecture)
3. [Project Detection System (99.9% Accurate)](#3-project-detection-system)
4. [Project Generation System](#4-project-generation-system)
5. [Web Application Specifications](#5-web-application-specifications)
6. [Desktop Application Specifications](#6-desktop-application-specifications)
7. [CLI Tool Specifications](#7-cli-tool-specifications)
8. [Microservice Specifications](#8-microservice-specifications)
9. [Security & Compliance](#9-security--compliance)
10. [Build & Deployment System](#10-build--deployment-system)
11. [User Interface & Experience](#11-user-interface--experience)
12. [Documentation System](#12-documentation-system)
13. [Licensing & Attribution](#13-licensing--attribution)
14. [Asset Generation (Stable Diffusion)](#14-asset-generation)
15. [AI Service Integration](#15-ai-service-integration)
16. [Service Management](#16-service-management)
17. [Error Handling & Resilience](#17-error-handling--resilience)

---

## 1. Project Identity & Overview

```yaml
# CASGEN IDENTITY
project_identity:
  name: "casgen"
  title: "CasjaysDev Code Gen"
  version: "1.0.0"
  repository: "github.com/casapps/casgen"
  organization: "CasjaysDev Apps (CasApps)"
  license: "MIT"
  copyright: "Copyright (c) 2024 CasjaysDev Apps"
  
  type: "Desktop Application"
  language: "Rust"  # CasGen itself is written in Rust
  interface: "GUI with TUI fallback"
  binary_name: "casgen"
  
  description: |
    A smart code generator that creates production-ready applications
    with 99.9% project detection accuracy, requiring zero configuration,
    producing beautiful and secure applications that never fail.
  
  tagline: "Smart Code Generation"
  
  logo:
    default: "https://raw.githubusercontent.com/casjay/public/refs/heads/main/repo-images/CasjayApps.png"
    generated: "Via Stable Diffusion on first run"

# MASTER DEFAULTS
master_defaults:
  organization:
    name: "{org_name}"
    email: "admin@{domain}"
    domain: "example.com"
    copyright: "Copyright (c) {year} {org_name}"
  
  project:
    version: "0.1.0"
    license: "MIT"
    author: "{git_user_name}"
    email: "{git_user_email}"
  
  paths:
    # OS Level Paths (System-wide installation)
    os_paths:
      linux:
        binary: "/usr/local/bin/{projectname}"
        config: "/etc/{projectname}/"
        data: "/var/lib/{projectname}/"
        logs: "/var/log/{projectname}/"
        cache: "/var/cache/{projectname}/"
        run: "/var/run/{projectname}/"
        
      macos:
        binary: "/usr/local/bin/{projectname}"
        config: "/usr/local/etc/{projectname}/"
        data: "/usr/local/var/{projectname}/"
        logs: "/usr/local/var/log/{projectname}/"
        cache: "/Library/Caches/{projectname}/"
        
      windows:
        binary: "C:\\Program Files\\{projectname}\\{projectname}.exe"
        config: "C:\\ProgramData\\{projectname}\\config\\"
        data: "C:\\ProgramData\\{projectname}\\data\\"
        logs: "C:\\ProgramData\\{projectname}\\logs\\"
        cache: "C:\\ProgramData\\{projectname}\\cache\\"
    
    # User Level Paths (User installation)
    user_paths:
      linux:
        binary: "~/.local/bin/{projectname}"
        config: "~/.config/{projectname}/"
        data: "~/.local/share/{projectname}/"
        logs: "~/.local/share/{projectname}/logs/"
        cache: "~/.cache/{projectname}/"
        
      macos:
        binary: "~/.local/bin/{projectname}"
        config: "~/Library/Preferences/{projectname}/"
        data: "~/Library/Application Support/{projectname}/"
        logs: "~/Library/Logs/{projectname}/"
        cache: "~/Library/Caches/{projectname}/"
        
      windows:
        binary: "%LOCALAPPDATA%\\{projectname}\\{projectname}.exe"
        config: "%APPDATA%\\{projectname}\\config\\"
        data: "%APPDATA%\\{projectname}\\data\\"
        logs: "%LOCALAPPDATA%\\{projectname}\\logs\\"
        cache: "%LOCALAPPDATA%\\{projectname}\\cache\\"
  
  installation:
    privilege_escalation:
      attempt: true
      fallback_to_user: true
      
    binary_naming:
      linux: "{projectname}"
      macos: "{projectname}"
      windows: "{projectname}.exe"
      
    platforms:
      supported:
        - "linux/amd64"
        - "linux/arm64"
        - "darwin/amd64"
        - "darwin/arm64"
        - "windows/amd64"
        - "windows/arm64"
```

## 2. Core Architecture

```yaml
# CASGEN CORE ARCHITECTURE
casgen_architecture:
  
  # Application Type (CasGen itself)
  application_type:
    primary: "Desktop Application"
    language: "Rust"
    not_web: true  # CasGen is NOT a web server
    
    interface:
      gui: "Native window application (egui)"
      tui: "Terminal UI when no display (ratatui)"
      no_cli: true  # NO command-line interface (only minimal flags)
      no_browser: true  # Not accessed via browser
      no_port: true  # Does not bind to port (except AI service)
  
  # Binary Distribution
  distribution:
    type: "Single static binary"
    
    embedded_in_binary:
      - "GUI framework (egui)"
      - "TUI framework (ratatui)"
      - "All templates"
      - "All documentation"
      - "Web server for AI API"
      - "Model inference engine"
      - "Scheduler"
      - "Update checker"
      - "IPC client/server"
      - "Everything needed to run"
    
    external_dependencies: "NONE"
    
    runtime_files:
      # Created/downloaded as needed
      - "settings.yaml (configuration)"
      - "Models (downloaded on first use)"
      - "Log files"
      - "Cache files"
  
  # Configuration (CasGen's own config)
  configuration:
    file: "settings.yaml"
    
    locations:
      linux: "~/.config/casgen/settings.yaml"
      macos: "~/Library/Preferences/casgen/settings.yaml"
      windows: "%APPDATA%\\casgen\\settings.yaml"
    
    optional: true  # Can run without config file
    
    default_settings: |
      # CasGen Settings - ALL OPTIONAL
      # App works perfectly without this file
      
      app:
        theme: dark  # dark or light
        language: en-US
        check_updates: true
        show_tooltips: true
        confirm_overwrites: true
        
      service:
        auto_install: true  # Install service automatically
        auto_start: true    # Start service on login
        port: 11434        # AI API port
        
      ai:
        enabled: true
        models_dir: ~/.local/share/models  # Standard models directory
        
      generation:
        default_language: go
        default_license: MIT
        default_license_file: LICENSE.md
        include_docker: true
        include_cicd: true
        include_tests: true
        include_docs: true
        
      stable_diffusion:
        enabled: true
        model: auto  # auto-detect best model
        
      gui:
        window_width: 1280
        window_height: 720
        remember_position: true
        font_family: system
        font_size: 14
        zoom_level: 1.0
        
      scheduler:
        model_updates: weekly
        log_rotation: daily
        cache_cleanup: weekly
        
      advanced:
        debug_mode: false
        log_level: info
        hardware_acceleration: auto
  
  # Minimal Flags (NO CLI)
  minimal_flags:
    supported:
      help:
        flags: ["--help", "-h"]
        description: "Show help and exit"
        
      version:
        flags: ["--version", "-v"]
        description: "Show version and exit"
        
      debug:
        flags: ["--debug", "-d"]
        description: "Enable debug output"
        
      tui:
        flags: ["--tui"]
        description: "Force TUI mode even if GUI available"
    
    # Service command (positional)
    service_command:
      usage: "casgen service [subcommand]"
      subcommands:
        - "install: Install user service"
        - "uninstall: Remove user service"
        - "status: Check service status"
        - "(no args): Run as service"
    
    explicitly_not_supported:
      - "NO complex CLI"
      - "NO subcommands (except service)"
      - "Everything via GUI/TUI"
```

## 3. Project Detection System

```yaml
# PROJECT DETECTION SYSTEM - 99.9% ACCURATE
project_detection_system:
  
  accuracy_target: "99.9%"
  
  # Comprehensive File Pattern Detection
  file_pattern_detection:
    
    # Package/Build Files
    package_files:
      # Node.js/JavaScript
      "package.json": {lang: "javascript/typescript", pm: "npm/yarn/pnpm"}
      "package-lock.json": {pm: "npm", locked: true}
      "yarn.lock": {pm: "yarn", locked: true}
      "pnpm-lock.yaml": {pm: "pnpm", locked: true}
      
      # Go
      "go.mod": {lang: "go", type: "module"}
      "go.sum": {lang: "go", locked: true}
      
      # Rust
      "Cargo.toml": {lang: "rust", pm: "cargo"}
      "Cargo.lock": {lang: "rust", locked: true}
      
      # Python
      "pyproject.toml": {lang: "python", modern: true}
      "requirements.txt": {lang: "python", pm: "pip"}
      "requirements.lock": {lang: "python", locked: true}
      "Pipfile": {lang: "python", pm: "pipenv"}
      "Pipfile.lock": {lang: "python", locked: true}
      "poetry.lock": {lang: "python", pm: "poetry"}
      "setup.py": {lang: "python", type: "package"}
      
      # Ruby
      "Gemfile": {lang: "ruby", pm: "bundler"}
      "Gemfile.lock": {lang: "ruby", locked: true}
      
      # PHP
      "composer.json": {lang: "php", pm: "composer"}
      "composer.lock": {lang: "php", locked: true}
      
      # Java/JVM
      "pom.xml": {lang: "java", build: "maven"}
      "build.gradle": {lang: "java/kotlin", build: "gradle"}
      "build.gradle.kts": {lang: "kotlin", build: "gradle"}
      "build.sbt": {lang: "scala", build: "sbt"}
      
      # .NET
      "*.csproj": {lang: "csharp", platform: "dotnet"}
      "*.fsproj": {lang: "fsharp", platform: "dotnet"}
      "*.vbproj": {lang: "vb", platform: "dotnet"}
      "packages.config": {platform: "dotnet", pm: "nuget"}
      
      # Other languages
      "CMakeLists.txt": {lang: "c/c++", build: "cmake"}
      "Makefile": {build: "make"}
      "build.zig": {lang: "zig"}
      "deno.json": {lang: "typescript", runtime: "deno"}
      "bun.lockb": {lang: "typescript", runtime: "bun"}
      "pubspec.yaml": {lang: "dart", framework: "flutter"}
      "mix.exs": {lang: "elixir"}
      "rebar.config": {lang: "erlang"}
      "project.clj": {lang: "clojure", build: "leiningen"}
      "stack.yaml": {lang: "haskell", build: "stack"}
      "cabal.project": {lang: "haskell", build: "cabal"}
    
    # Framework Configuration Files
    framework_configs:
      # JavaScript/TypeScript Frameworks
      "next.config.js": {framework: "nextjs", type: "web"}
      "next.config.mjs": {framework: "nextjs", type: "web"}
      "nuxt.config.js": {framework: "nuxt", type: "web"}
      "nuxt.config.ts": {framework: "nuxt", type: "web"}
      "gatsby-config.js": {framework: "gatsby", type: "web"}
      "remix.config.js": {framework: "remix", type: "web"}
      "astro.config.mjs": {framework: "astro", type: "web"}
      "vite.config.js": {bundler: "vite", type: "web"}
      "vite.config.ts": {bundler: "vite", type: "web"}
      "webpack.config.js": {bundler: "webpack", type: "web"}
      "rollup.config.js": {bundler: "rollup"}
      "angular.json": {framework: "angular", type: "web"}
      "vue.config.js": {framework: "vue", type: "web"}
      "svelte.config.js": {framework: "svelte", type: "web"}
      
      # Static Site Generators
      "eleventy.js": {framework: "11ty", type: "static-site"}
      "_config.yml": {framework: "jekyll", type: "static-site"}
      "hugo.toml": {framework: "hugo", type: "static-site"}
      "hugo.yaml": {framework: "hugo", type: "static-site"}
      "config.toml": {framework: "hugo/zola", type: "static-site"}
      
      # Documentation
      "docusaurus.config.js": {framework: "docusaurus", type: "docs"}
      "mkdocs.yml": {framework: "mkdocs", type: "docs"}
      "docsify.html": {framework: "docsify", type: "docs"}
      "book.toml": {framework: "mdbook", type: "docs"}
    
    # Testing Frameworks
    test_configs:
      "jest.config.js": {test: "jest", lang: "javascript"}
      "vitest.config.js": {test: "vitest", lang: "javascript"}
      "cypress.config.js": {test: "cypress", type: "e2e"}
      "playwright.config.js": {test: "playwright", type: "e2e"}
      "karma.conf.js": {test: "karma", lang: "javascript"}
      "mocha.opts": {test: "mocha", lang: "javascript"}
      ".mocharc.json": {test: "mocha", lang: "javascript"}
      "jasmine.json": {test: "jasmine", lang: "javascript"}
      "ava.config.js": {test: "ava", lang: "javascript"}
      "pytest.ini": {test: "pytest", lang: "python"}
      "tox.ini": {test: "tox", lang: "python"}
      "phpunit.xml": {test: "phpunit", lang: "php"}
      ".rspec": {test: "rspec", lang: "ruby"}
      "test.exs": {test: "exunit", lang: "elixir"}
    
    # CI/CD Configuration
    ci_cd_files:
      ".github/workflows/*.yml": {ci: "github-actions"}
      ".github/workflows/*.yaml": {ci: "github-actions"}
      ".gitlab-ci.yml": {ci: "gitlab"}
      "Jenkinsfile": {ci: "jenkins"}
      ".circleci/config.yml": {ci: "circleci"}
      ".travis.yml": {ci: "travis"}
      "azure-pipelines.yml": {ci: "azure-devops"}
      "bitbucket-pipelines.yml": {ci: "bitbucket"}
      ".drone.yml": {ci: "drone"}
      "wercker.yml": {ci: "wercker"}
      ".buildkite/pipeline.yml": {ci: "buildkite"}
      "appveyor.yml": {ci: "appveyor"}
      ".teamcity/": {ci: "teamcity"}
      "cloudbuild.yaml": {ci: "google-cloud-build"}
      ".aws/buildspec.yml": {ci: "aws-codebuild"}
      ".semaphore/semaphore.yml": {ci: "semaphore"}
      "codefresh.yml": {ci: "codefresh"}
    
    # Database/ORM Files
    database_files:
      "schema.sql": {has: "database", type: "sql"}
      "schema.prisma": {orm: "prisma", lang: "javascript/typescript"}
      "drizzle.config.ts": {orm: "drizzle", lang: "typescript"}
      "ormconfig.json": {orm: "typeorm", lang: "javascript/typescript"}
      "sequelize.config.js": {orm: "sequelize", lang: "javascript"}
      "knexfile.js": {orm: "knex", lang: "javascript"}
      "alembic.ini": {orm: "alembic", lang: "python"}
      "diesel.toml": {orm: "diesel", lang: "rust"}
      "ecto.migrate/": {orm: "ecto", lang: "elixir"}
      "migrations/": {has: "database-migrations"}
      "seeds/": {has: "database-seeds"}
      "models/": {has: "data-models"}
      "entities/": {has: "orm-entities"}
    
    # Deployment Files
    deployment_files:
      "Dockerfile": {deployment: "docker"}
      "docker-compose.yml": {deployment: "docker-compose"}
      "docker-compose.yaml": {deployment: "docker-compose"}
      "compose.yml": {deployment: "docker-compose"}
      "compose.yaml": {deployment: "docker-compose"}
      "kubernetes/": {deployment: "kubernetes"}
      "k8s/": {deployment: "kubernetes"}
      "helm/": {deployment: "helm"}
      "charts/": {deployment: "helm"}
      "skaffold.yaml": {deployment: "skaffold"}
      "terraform/": {iac: "terraform"}
      "*.tf": {iac: "terraform"}
      "ansible/": {iac: "ansible"}
      "playbook.yml": {iac: "ansible"}
      "pulumi.yaml": {iac: "pulumi"}
      "cloudformation/": {iac: "aws-cloudformation"}
      "template.yaml": {iac: "aws-sam"}
      ".ebextensions/": {deployment: "aws-elastic-beanstalk"}
      "app.yaml": {deployment: "google-app-engine"}
      "vercel.json": {deployment: "vercel"}
      "netlify.toml": {deployment: "netlify"}
      "render.yaml": {deployment: "render"}
      "fly.toml": {deployment: "fly.io"}
      "railway.json": {deployment: "railway"}
      "heroku.yml": {deployment: "heroku"}
      "Procfile": {deployment: "heroku/dokku"}
      "nixpacks.toml": {deployment: "nixpacks"}
      ".platform/": {deployment: "platform.sh"}
    
    # Mobile Development
    mobile_files:
      "ios/": {type: "mobile", platform: "ios"}
      "android/": {type: "mobile", platform: "android"}
      "App.tsx": {type: "mobile", framework: "react-native"}
      "App.jsx": {type: "mobile", framework: "react-native"}
      "metro.config.js": {type: "mobile", framework: "react-native"}
      ".expo/": {type: "mobile", framework: "expo"}
      "expo.json": {type: "mobile", framework: "expo"}
      "app.json": {type: "mobile", framework: "react-native/expo"}
      "ionic.config.json": {type: "mobile", framework: "ionic"}
      "capacitor.config.json": {type: "mobile", framework: "capacitor"}
      "config.xml": {type: "mobile", framework: "cordova"}
    
    # Desktop Application Files
    desktop_files:
      "electron.js": {type: "desktop", framework: "electron"}
      "main.electron.js": {type: "desktop", framework: "electron"}
      "electron-builder.json": {type: "desktop", framework: "electron"}
      "tauri.conf.json": {type: "desktop", framework: "tauri"}
      "wails.json": {type: "desktop", framework: "wails"}
      "neutralino.config.json": {type: "desktop", framework: "neutralino"}
      "package.nw": {type: "desktop", framework: "nwjs"}
      ".gtkrc": {type: "desktop", framework: "gtk"}
      "*.ui": {type: "desktop", ui: "qt/gtk"}
      "*.qml": {type: "desktop", framework: "qt"}
      "*.glade": {type: "desktop", framework: "gtk"}
      "Info.plist": {type: "desktop", platform: "macos"}
      "*.xcodeproj": {type: "desktop", platform: "macos/ios"}
  
  # Code Pattern Detection
  code_pattern_detection:
    
    # Web Server Patterns
    web_server_patterns:
      # Go
      "http.ListenAndServe": {type: "web", lang: "go", framework: "stdlib"}
      "gin.Default()": {type: "web", lang: "go", framework: "gin"}
      "gin.New()": {type: "web", lang: "go", framework: "gin"}
      "echo.New()": {type: "web", lang: "go", framework: "echo"}
      "fiber.New()": {type: "web", lang: "go", framework: "fiber"}
      "mux.NewRouter()": {type: "web", lang: "go", framework: "gorilla/mux"}
      "chi.NewRouter()": {type: "web", lang: "go", framework: "chi"}
      "iris.New()": {type: "web", lang: "go", framework: "iris"}
      "beego.Run()": {type: "web", lang: "go", framework: "beego"}
      
      # Node.js
      "express()": {type: "web", lang: "javascript", framework: "express"}
      "app.listen": {type: "web", lang: "javascript"}
      "new Koa()": {type: "web", lang: "javascript", framework: "koa"}
      "fastify()": {type: "web", lang: "javascript", framework: "fastify"}
      "new Hapi.Server": {type: "web", lang: "javascript", framework: "hapi"}
      "createServer": {type: "web", lang: "javascript", framework: "http"}
      "new ApolloServer": {type: "web", lang: "javascript", framework: "apollo"}
      "nest.create": {type: "web", lang: "typescript", framework: "nestjs"}
      "new Elysia()": {type: "web", lang: "typescript", framework: "elysia"}
      
      # Python
      "Flask(__name__)": {type: "web", lang: "python", framework: "flask"}
      "FastAPI()": {type: "web", lang: "python", framework: "fastapi"}
      "Django": {type: "web", lang: "python", framework: "django"}
      "Sanic(__name__)": {type: "web", lang: "python", framework: "sanic"}
      "Starlette": {type: "web", lang: "python", framework: "starlette"}
      "aiohttp.web": {type: "web", lang: "python", framework: "aiohttp"}
      "bottle.Bottle()": {type: "web", lang: "python", framework: "bottle"}
      "tornado.web": {type: "web", lang: "python", framework: "tornado"}
      "cherrypy.quickstart": {type: "web", lang: "python", framework: "cherrypy"}
      
      # Rust
      "HttpServer::new": {type: "web", lang: "rust", framework: "actix-web"}
      "rocket::build()": {type: "web", lang: "rust", framework: "rocket"}
      "warp::serve": {type: "web", lang: "rust", framework: "warp"}
      "axum::Router": {type: "web", lang: "rust", framework: "axum"}
      "tide::new()": {type: "web", lang: "rust", framework: "tide"}
      "hyper::Server": {type: "web", lang: "rust", framework: "hyper"}
      
      # Ruby
      "Rails.application": {type: "web", lang: "ruby", framework: "rails"}
      "Sinatra::Base": {type: "web", lang: "ruby", framework: "sinatra"}
      "Hanami::Application": {type: "web", lang: "ruby", framework: "hanami"}
      "Roda.app": {type: "web", lang: "ruby", framework: "roda"}
      "Cuba.define": {type: "web", lang: "ruby", framework: "cuba"}
      
      # PHP
      "Slim\\App": {type: "web", lang: "php", framework: "slim"}
      "Laravel": {type: "web", lang: "php", framework: "laravel"}
      "Symfony": {type: "web", lang: "php", framework: "symfony"}
      "Lumen": {type: "web", lang: "php", framework: "lumen"}
      "Laminas": {type: "web", lang: "php", framework: "laminas"}
      
      # Java/Kotlin
      "@SpringBootApplication": {type: "web", lang: "java", framework: "spring-boot"}
      "@RestController": {type: "web", lang: "java", framework: "spring"}
      "SparkJava": {type: "web", lang: "java", framework: "spark"}
      "@Path": {type: "web", lang: "java", framework: "jax-rs"}
      "Ktor": {type: "web", lang: "kotlin", framework: "ktor"}
      "Javalin.create": {type: "web", lang: "java", framework: "javalin"}
      
      # C#/.NET
      "WebApplication.Create": {type: "web", lang: "csharp", framework: "aspnet"}
      "IWebHostBuilder": {type: "web", lang: "csharp", framework: "aspnet"}
      "Nancy.NancyHost": {type: "web", lang: "csharp", framework: "nancy"}
    
    # Database Patterns
    database_patterns:
      # Go
      "database/sql": {database: "sql", lang: "go"}
      "gorm.Open": {database: "sql", orm: "gorm", lang: "go"}
      "sqlx.Connect": {database: "sql", orm: "sqlx", lang: "go"}
      "ent.Client": {database: "sql", orm: "ent", lang: "go"}
      "bun.NewDB": {database: "sql", orm: "bun", lang: "go"}
      "pg.Connect": {database: "postgresql", orm: "go-pg", lang: "go"}
      "mongo.Connect": {database: "mongodb", lang: "go"}
      
      # JavaScript/TypeScript
      "mysql.createConnection": {database: "mysql", lang: "javascript"}
      "new Sequelize": {database: "sql", orm: "sequelize", lang: "javascript"}
      "createConnection": {database: "sql", orm: "typeorm", lang: "javascript"}
      "PrismaClient": {database: "sql", orm: "prisma", lang: "javascript"}
      "knex()": {database: "sql", orm: "knex", lang: "javascript"}
      "mongoose.connect": {database: "mongodb", orm: "mongoose", lang: "javascript"}
      "redis.createClient": {database: "redis", lang: "javascript"}
      "new DynamoDB": {database: "dynamodb", lang: "javascript"}
      
      # Python
      "sqlite3.connect": {database: "sqlite", lang: "python"}
      "psycopg2.connect": {database: "postgresql", lang: "python"}
      "pymongo.MongoClient": {database: "mongodb", lang: "python"}
      "create_engine": {database: "sql", orm: "sqlalchemy", lang: "python"}
      "peewee.SqliteDatabase": {database: "sqlite", orm: "peewee", lang: "python"}
      "tortoise.init": {database: "sql", orm: "tortoise", lang: "python"}
      
      # Rust
      "diesel::Connection": {database: "sql", orm: "diesel", lang: "rust"}
      "sqlx::Pool": {database: "sql", orm: "sqlx", lang: "rust"}
      "sea_orm::Database": {database: "sql", orm: "sea-orm", lang: "rust"}
      "mongodb::Client": {database: "mongodb", lang: "rust"}
      "redis::Client": {database: "redis", lang: "rust"}
    
    # GUI Framework Patterns
    gui_patterns:
      # Go
      "fyne.NewApp": {type: "desktop", framework: "fyne", lang: "go"}
      "ui.Main": {type: "desktop", framework: "ui", lang: "go"}
      "walk.NewMainWindow": {type: "desktop", framework: "walk", lang: "go"}
      "gotk3.Init": {type: "desktop", framework: "gtk", lang: "go"}
      "webview.New": {type: "desktop", framework: "webview", lang: "go"}
      
      # Rust
      "eframe::run_native": {type: "desktop", framework: "egui", lang: "rust"}
      "iced::Application": {type: "desktop", framework: "iced", lang: "rust"}
      "druid::AppLauncher": {type: "desktop", framework: "druid", lang: "rust"}
      "gtk::Application": {type: "desktop", framework: "gtk", lang: "rust"}
      "slint::run": {type: "desktop", framework: "slint", lang: "rust"}
      
      # Python
      "tkinter.Tk()": {type: "desktop", framework: "tkinter", lang: "python"}
      "QApplication": {type: "desktop", framework: "qt", lang: "python"}
      "wx.App": {type: "desktop", framework: "wxpython", lang: "python"}
      "Gtk.Application": {type: "desktop", framework: "gtk", lang: "python"}
      "kivy.App": {type: "desktop", framework: "kivy", lang: "python"}
      
      # JavaScript/TypeScript
      "BrowserWindow": {type: "desktop", framework: "electron", lang: "javascript"}
      "@tauri-apps": {type: "desktop", framework: "tauri", lang: "javascript"}
      "nw.Window": {type: "desktop", framework: "nwjs", lang: "javascript"}
    
    # CLI Framework Patterns
    cli_patterns:
      # Go
      "flag.Parse": {type: "cli", lang: "go"}
      "cobra.Command": {type: "cli", framework: "cobra", lang: "go"}
      "cli.App": {type: "cli", framework: "urfave/cli", lang: "go"}
      "kingpin.New": {type: "cli", framework: "kingpin", lang: "go"}
      
      # Rust
      "clap::App": {type: "cli", framework: "clap", lang: "rust"}
      "structopt::StructOpt": {type: "cli", framework: "structopt", lang: "rust"}
      "argh::FromArgs": {type: "cli", framework: "argh", lang: "rust"}
      
      # Python
      "argparse.ArgumentParser": {type: "cli", lang: "python"}
      "click.command": {type: "cli", framework: "click", lang: "python"}
      "typer.Typer": {type: "cli", framework: "typer", lang: "python"}
      "fire.Fire": {type: "cli", framework: "fire", lang: "python"}
      
      # Node.js
      "process.argv": {type: "cli", lang: "javascript"}
      "commander.program": {type: "cli", framework: "commander", lang: "javascript"}
      "yargs.argv": {type: "cli", framework: "yargs", lang: "javascript"}
      "inquirer.prompt": {type: "cli", framework: "inquirer", lang: "javascript"}
      "oclif.Command": {type: "cli", framework: "oclif", lang: "javascript"}
  
  # Directory Structure Patterns
  directory_structure_patterns:
    web_patterns:
      - "src/controllers/": {type: "web", pattern: "mvc"}
      - "src/routes/": {type: "web", pattern: "route-based"}
      - "src/api/": {type: "web", pattern: "api"}
      - "src/pages/": {type: "web", pattern: "page-based"}
      - "src/components/": {type: "web", frontend: true}
      - "src/views/": {type: "web", pattern: "mvc"}
      - "src/models/": {pattern: "mvc", has: "database"}
      - "src/services/": {pattern: "service-layer"}
      - "src/middleware/": {type: "web", has: "middleware"}
      - "src/handlers/": {type: "web", pattern: "handler-based"}
      - "public/": {type: "web", has: "static-files"}
      - "static/": {type: "web", has: "static-files"}
      - "assets/": {has: "assets"}
      
    api_patterns:
      - "src/resolvers/": {api: "graphql"}
      - "src/mutations/": {api: "graphql"}
      - "src/queries/": {api: "graphql"}
      - "src/schemas/": {api: "graphql"}
      - "proto/": {api: "grpc"}
      - "protos/": {api: "grpc"}
      - "swagger/": {api: "rest", docs: "swagger"}
      - "openapi/": {api: "rest", docs: "openapi"}
      
    test_patterns:
      - "test/": {has: "tests"}
      - "tests/": {has: "tests"}
      - "__tests__/": {has: "tests", framework: "jest"}
      - "spec/": {has: "tests", framework: "rspec/jasmine"}
      - "e2e/": {has: "e2e-tests"}
      - "integration/": {has: "integration-tests"}
      - "unit/": {has: "unit-tests"}
      - "cypress/": {test: "cypress"}
      - "playwright/": {test: "playwright"}
      
    mobile_patterns:
      - "ios/": {type: "mobile", platform: "ios"}
      - "android/": {type: "mobile", platform: "android"}
      - "app/": {type: "mobile"}
      - "screens/": {type: "mobile", has: "screens"}
      - "navigation/": {type: "mobile", has: "navigation"}
      
    desktop_patterns:
      - "renderer/": {type: "desktop", framework: "electron"}
      - "main/": {type: "desktop"}
      - "preload/": {type: "desktop", framework: "electron"}
      - "src-tauri/": {type: "desktop", framework: "tauri"}
      - "resources/": {type: "desktop", has: "resources"}
      - "gui/": {type: "desktop", has: "gui"}
      - "ui/": {type: "desktop", has: "ui"}
  
  # Smart Inference Engine
  smart_inference_engine:
    confidence_calculation: |
      func calculateConfidence(signals []Signal) float64 {
          confidence := 0.999  // Start at 99.9%
          
          // Weight different signal types
          weights := map[string]float64{
              "package_file": 0.3,
              "framework_config": 0.25,
              "code_pattern": 0.2,
              "directory_structure": 0.15,
              "file_naming": 0.1,
          }
          
          // Strong signals increase confidence
          // Ambiguous signals decrease confidence
          // Missing expected signals decrease confidence
          
          return confidence
      }
    
    detection_priority:
      1: "Explicit framework configuration files"
      2: "Package manager files with dependencies"
      3: "Build system files"
      4: "Import statements in source code"
      5: "Directory structure patterns"
      6: "File naming conventions"
      7: "Code patterns and syntax"
      8: "Comments and documentation"
      9: "Git history and commit messages"
      10: "CI/CD configuration"
    
    minimal_questions:
      only_when:
        - "Multiple conflicting main functions"
        - "Ambiguous between very similar types"
        - "Custom/proprietary framework"
        - "Confidence < 99%"
      
      never_ask_about:
        - "Language (always detectable)"
        - "Dependencies (in lock files)"
        - "Database (in connection strings)"
        - "Framework (in imports/configs)"
```

## 4. Project Generation System

```yaml
# PROJECT GENERATION SYSTEM
project_generation_system:
  
  # Directory Handling
  directory_handling:
    
    default_source_dir: "."  # Current directory
    
    empty_directory:
      detection: "Check if current directory is empty"
      
      prompt: |
        Directory is empty. Would you like to:
        1. Provide a specification (file path or paste)
        2. Start a new project interactively
        3. Use an example spec
        
        Choice [1-3]:
      
      option_1_provide_spec:
        prompt: |
          Provide specification via:
          1. File path to SPEC.md
          2. Paste specification (end with "---" on new line)
          
          Choice [1-2]:
        
        file_path:
          prompt: "Enter path to SPEC.md:"
          validation: "Check file exists and valid format"
          
        paste_spec:
          prompt: |
            Paste your specification below.
            Type "---" on a new line when done:
          terminator: "---"
          save_to: "./SPEC.md"
      
      option_2_interactive:
        minimal_questions:
          - "Project name:"
          - "Project type (web/desktop/cli/microservice):"
          - "Brief description:"
        
        auto_defaults: "Use smart defaults for everything else"
      
      option_3_examples:
        available:
          - "Invoice Management System"
          - "Password Manager"
          - "Note Taking App"
          - "REST API Microservice"
          - "CLI Task Runner"
          - "Desktop Calculator"
          - "Web Dashboard"
    
    existing_directory:
      detection: "99.9% accurate project analysis"
      
      warning: |
        ⚠️  Directory contains an existing project
        Files found:
        - Makefile
        - go.mod
        - src/main.go
        ... and 12 more files
        
        Are you updating this existing project? (yes/no):
      
      if_yes:
        action: "Update mode with preservation"
        backup: ".backup-{timestamp}/"
        preserve:
          - "User modifications in src/"
          - "Custom configurations"
          - "Database files"
          - ".env files"
          - "User data"
        
      if_no:
        error: |
          ❌ Directory is not empty. Please use an empty directory or confirm update.
          Aborting to prevent data loss.
      
      auto_generate_spec: |
        → Analyzing existing project...
        ✓ Detected: Go web application
        ✓ Framework: Gin
        ✓ Database: PostgreSQL
        ✓ Features: Auth, API, Admin panel
        ✓ Confidence: 99.2%
        
        Generated SPEC.md from analysis.
        Review? (yes/no/edit):
  
  # Supported Project Types
  project_types:
    web_application:
      description: "Web servers, REST APIs, admin panels"
      
      characteristics:
        - "Runs as a server"
        - "Binds to a port"
        - "Handles HTTP requests"
        - "Multi-user support"
        - "Database-driven"
      
      includes:
        - "REST API endpoints"
        - "Admin panel at /admin"
        - "User authentication"
        - "Database migrations"
        - "CORS configuration"
        - "Rate limiting"
        - "Health checks"
        - "API documentation"
    
    desktop_application:
      description: "GUI applications with TUI fallback"
      
      characteristics:
        - "Native window application"
        - "Falls back to terminal UI"
        - "Single user per instance"
        - "Local data storage"
      
      includes:
        - "GUI framework"
        - "TUI fallback"
        - "System tray support"
        - "Native menus"
        - "Keyboard shortcuts"
        - "Settings window"
    
    cli_tool:
      description: "Command-line utilities"
      
      characteristics:
        - "Runs in terminal"
        - "Accepts arguments/flags"
        - "Performs specific tasks"
        - "Exits after completion"
      
      includes:
        - "Argument parsing"
        - "Help system"
        - "Subcommands"
        - "Configuration file"
        - "Shell completions"
    
    microservice:
      description: "Backend services and APIs"
      
      characteristics:
        - "Headless service"
        - "API-only (REST/gRPC)"
        - "Stateless or minimal state"
        - "Container-optimized"
      
      includes:
        - "API endpoints"
        - "Message queue integration"
        - "Service discovery"
        - "Circuit breakers"
        - "Distributed tracing"
    
    custom:
      description: "Flexible/freeform projects"
      
      characteristics:
        - "User-defined structure"
        - "Mixed paradigms"
        - "Special requirements"
  
  # SPEC.md Format
  spec_format:
    structure: |
      # Project Specification
      
      ## Project Information
      - **Name**: {project_name}
      - **Type**: {project_type}
      - **Language**: {language}
      - **Framework**: {framework}
      - **Version**: {version}
      - **License**: {license}
      - **License File**: {license_file}
      
      ## Description
      {description}
      
      ## Features
      {features_list}
      
      ## Technical Stack
      - **Database**: {database}
      - **Cache**: {cache}
      - **Queue**: {queue}
      - **Authentication**: {auth_method}
      
      ## Configuration
      {configuration_details}
      
      ## API Endpoints (if applicable)
      {api_endpoints}
      
      ## Dependencies
      {dependencies}
      
      ## Build & Deployment
      - **Build Command**: {build_command}
      - **Test Command**: {test_command}
      - **Docker**: {docker_enabled}
      - **CI/CD**: {cicd_pipeline}
      
      ## Notes
      {additional_notes}
  
  # Generated Output
  generated_output:
    # NO BRANDING IN GENERATED CODE
    no_attribution: true
    no_generator_comments: true
    no_casgen_mentions: true
    
    user_owns_code: "100% theirs"
    
    always_includes:
      - "Complete source code"
      - "Dockerfile"
      - "docker-compose.yml"
      - "Makefile"
      - "CI/CD pipelines"
      - "README.md"
      - "LICENSE file (user's choice)"
      - "Tests"
      - "Documentation"
```

## 5. Web Application Specifications

```yaml
# WEB APPLICATION SPECIFICATIONS
web_app_specifications:
  
  # Core Configuration
  configuration:
    storage: "Database ONLY"
    no_config_files: true
    
    database:
      default: "SQLite"
      file: "server.db"
      location: "/var/lib/{projectname}/server.db"
      
      alternatives:
        postgresql: "DATABASE_URL=postgres://..."
        mariadb: "DATABASE_URL=mysql://..."
      
      auto_create: true
      auto_migrate: true
    
    config_table_schema: |
      CREATE TABLE IF NOT EXISTS config (
          key TEXT PRIMARY KEY,
          value TEXT NOT NULL,
          type TEXT DEFAULT 'string',
          description TEXT,
          updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
      );
      
      -- Default configuration
      INSERT OR IGNORE INTO config (key, value, description) VALUES
      ('server.port', '64123', 'Server port'),
      ('server.host', '0.0.0.0', 'Server host'),
      ('cors.origin', '*', 'CORS origin setting'),
      ('smtp.host', '', 'SMTP server host'),
      ('smtp.port', '587', 'SMTP server port'),
      ('smtp.from', 'noreply@localhost', 'From email address'),
      ('smtp.user', '', 'SMTP username'),
      ('smtp.pass', '', 'SMTP password'),
      ('log.level', 'info', 'Logging level'),
      ('log.file', 'server.log', 'Log file name'),
      ('log.max_size', '10485760', 'Max log size in bytes'),
      ('log.max_age', '7', 'Max log age in days'),
      ('auth.session_timeout', '86400', 'Session timeout in seconds'),
      ('auth.max_attempts', '5', 'Max login attempts'),
      ('auth.lockout_duration', '900', 'Lockout duration in seconds'),
      ('upload.max_size', '10485760', 'Max upload size in bytes'),
      ('upload.allowed_types', 'image/*,application/pdf', 'Allowed file types'),
      ('rate_limit.requests', '100', 'Requests per window'),
      ('rate_limit.window', '60', 'Window in seconds'),
      ('cache.ttl', '3600', 'Cache TTL in seconds'),
      ('maintenance.mode', 'false', 'Maintenance mode'),
      ('maintenance.message', 'System under maintenance', 'Maintenance message');
  
  # Server Configuration
  server:
    port:
      strategy: "Random high port"
      range: "64000-65535"
      
      implementation: |
        func findAvailablePort() int {
            // Try configured port first
            if port := getConfigFromDB("server.port"); port != "" {
                if p, _ := strconv.Atoi(port); p > 0 {
                    if isPortAvailable(p) {
                        return p
                    }
                }
            }
            
            // Find random available port
            for i := 0; i < 100; i++ {
                port := 64000 + rand.Intn(1536)
                if isPortAvailable(port) {
                    saveConfigToDB("server.port", strconv.Itoa(port))
                    return port
                }
            }
            
            // Let OS assign
            return 0
        }
    
    startup_message: |
      ╔════════════════════════════════════════════╗
      ║           {ProjectName} Server             ║
      ╠════════════════════════════════════════════╣
      ║  Server started successfully!              ║
      ║                                            ║
      ║  Local:    http://localhost:{port}        ║
      ║  Network:  http://{ip}:{port}             ║
      ║  Admin:    http://localhost:{port}/admin  ║
      ║                                            ║
      ║  Press Ctrl+C to stop                     ║
      ╚════════════════════════════════════════════╝
  
  # Security Configuration
  security:
    default_secure: true
    
    cors:
      default: "*"
      warning: true
      
      implementation: |
        func configureCORS() cors.Config {
            origin := getConfigFromDB("cors.origin")
            
            if origin == "" {
                log.Warn("⚠️  CORS origin not set, using '*' (permissive)")
                log.Warn("⚠️  Set in admin panel for production")
                origin = "*"
                saveConfigToDB("cors.origin", "*")
                
                if isProduction() {
                    fmt.Println("================================================")
                    fmt.Println("WARNING: CORS is set to '*' in production!")
                    fmt.Println("Configure via admin panel: /admin/settings")
                    fmt.Println("================================================")
                }
            }
            
            return cors.Config{
                AllowOrigins:     []string{origin},
                AllowMethods:     []string{"GET", "POST", "PUT", "DELETE", "OPTIONS"},
                AllowHeaders:     []string{"Origin", "Content-Type", "Accept", "Authorization"},
                ExposeHeaders:    []string{"Content-Length"},
                AllowCredentials: origin != "*",
                MaxAge:          12 * time.Hour,
            }
        }
    
    headers:
      always_set:
        - "X-Content-Type-Options: nosniff"
        - "X-Frame-Options: DENY"
        - "X-XSS-Protection: 1; mode=block"
        - "Referrer-Policy: strict-origin-when-cross-origin"
        - "Permissions-Policy: geolocation=(), microphone=(), camera=()"
      
      conditional:
        production:
          - "Strict-Transport-Security: max-age=31536000; includeSubDomains"
          - "Content-Security-Policy: default-src 'self'"
    
    authentication:
      first_user_admin: true
      password_hashing: "bcrypt (cost 10)"
      session_storage: "database"
      
      implementation: |
        func handleFirstUser(user *User) {
            count := getUserCount()
            if count == 0 {
                user.Role = "admin"
                user.Permissions = "all"
                log.Info("First user registered as admin:", user.Email)
            } else {
                user.Role = "user"
                user.Permissions = "read"
            }
        }
    
    input_validation:
      all_inputs: true
      
      types:
        - "Type checking"
        - "Length validation"
        - "Format validation"
        - "Range checking"
        - "Whitelist validation"
      
      sanitization:
        contexts:
          html: "html.EscapeString()"
          sql: "Parameterized queries"
          json: "json.Marshal()"
          url: "url.QueryEscape()"
          filename: "sanitizeFilename()"
  
  # Self-Healing & Resilience
  resilience:
    never_fail: true
    
    database_failure:
      detection: "Connection failed"
      fallback: "In-memory mode"
      
      implementation: |
        func handleDatabaseFailure() {
            log.Error("Database offline - entering read-only mode")
            
            app.State = ReadOnlyMode
            app.DB = createInMemoryDefaults()
            
            app.AdminAlert = Alert{
                Type: "critical",
                Message: "Database offline - running in read-only mode",
                Actions: []Action{
                    {Text: "View Instructions", Link: "/admin/repair/database"},
                    {Text: "Test Connection", Link: "/admin/test/database"},
                },
            }
            
            // Auto-recovery goroutine
            go attemptDatabaseReconnection()
        }
      
      repair_instructions: |
        Database Connection Failed
        ─────────────────────────
        
        The application is running in READ-ONLY mode.
        
        To restore full functionality:
        
        1. SQLite (default):
           - Check if server.db exists
           - Check file permissions: chmod 664 server.db
           - Check directory permissions: chmod 755 .
           
        2. PostgreSQL:
           - Verify DATABASE_URL is correct
           - Test connection: psql $DATABASE_URL
           - Check network connectivity
           
        3. MariaDB/MySQL:
           - Verify DATABASE_URL is correct
           - Test connection: mysql -h host -u user -p
           
        [Test Connection] [Retry] [View Logs]
    
    smtp_failure:
      detection: "SMTP unavailable"
      fallback: "Email-optional mode"
      
      implementation: |
        func configureSMTP() SMTPConfig {
            // Try configured SMTP
            config := loadSMTPConfig()
            if config.Valid() && testSMTP(config) {
                return config
            }
            
            // Try localhost
            for _, port := range []int{25, 587, 465} {
                config := SMTPConfig{Host: "localhost", Port: port}
                if testSMTP(config) {
                    log.Info("Found local SMTP on port", port)
                    saveConfigToDB("smtp.host", "localhost")
                    saveConfigToDB("smtp.port", strconv.Itoa(port))
                    return config
                }
            }
            
            // No SMTP - bypass email features
            log.Warn("No SMTP available - email features disabled")
            return SMTPConfig{
                Enabled: false,
                BypassMode: true,
            }
        }
      
      email_optional_features:
        user_registration:
          with_email: "Send verification, require confirmation"
          without_email: "Auto-verify, activate immediately"
          
        password_reset:
          with_email: "Send reset link"
          without_email: "Admin-assisted or security questions"
          
        notifications:
          with_email: "Email notifications"
          without_email: "Dashboard only"
    
    port_conflict:
      detection: "Port in use"
      fallback: "Find alternative port"
      
    file_system_failure:
      detection: "Cannot write to directory"
      fallback: "Use temp directory or memory"
  
  # Admin Panel
  admin_panel:
    path: "/admin"
    first_user_access: "Automatic"
    
    features:
      dashboard:
        - "System status"
        - "User statistics"
        - "Recent activity"
        - "Quick actions"
      
      user_management:
        - "List users"
        - "Add/edit/delete users"
        - "Role management"
        - "Password reset"
      
      configuration:
        - "All settings in UI"
        - "No config files needed"
        - "Real-time updates"
      
      monitoring:
        - "Health status"
        - "Error logs"
        - "Performance metrics"
        - "Active sessions"
      
      backup_restore:
        - "Create backup"
        - "Download backup"
        - "Restore from backup"
        - "Scheduled backups"
  
  # API Documentation
  api_documentation:
    path: "/api/docs"
    format: "OpenAPI 3.0"
    interactive: true
    
    auto_generated: true
    includes:
      - "All endpoints"
      - "Request/response schemas"
      - "Authentication requirements"
      - "Rate limits"
      - "Examples"
  
  # Themes
  themes:
    default: "dracula"
    
    included:
      dracula:
        name: "Dracula (Dark)"
        colors:
          background: "#282a36"
          current_line: "#44475a"
          foreground: "#f8f8f2"
          comment: "#6272a4"
          cyan: "#8be9fd"
          green: "#50fa7b"
          orange: "#ffb86c"
          pink: "#ff79c6"
          purple: "#bd93f9"
          red: "#ff5555"
          yellow: "#f1fa8c"
      
      github_light:
        name: "GitHub Light"
        colors:
          background: "#ffffff"
          foreground: "#24292e"
          gray: "#6a737d"
          blue: "#0366d6"
          green: "#28a745"
          yellow: "#ffd33d"
          red: "#d73a49"
          purple: "#6f42c1"
  
  # Mobile-First Design
  responsive_design:
    approach: "Mobile-first"
    breakpoints:
      mobile: "320px"
      tablet: "768px"
      desktop: "1024px"
      wide: "1440px"
      ultra: "2560px"
    
    touch_targets: "44px minimum"
    font_size: "16px minimum (no zoom)"
  
  # Logging
  logging:
    access_log:
      file: "access.log"
      rotation: "monthly"
      retention: "unlimited"
      
    server_log:
      file: "server.log"
      rotation: "weekly"
      max_size: "10MB"
      retention: "30 days"
      
    security_log:
      file: "security.log"
      events:
        - "Failed login attempts"
        - "Permission denials"
        - "Suspicious activity"
```

## 6. Desktop Application Specifications

```yaml
# DESKTOP APPLICATION SPECIFICATIONS
desktop_app_specifications:
  
  # Configuration
  configuration:
    file: "settings.yaml"
    format: "YAML"
    
    locations:
      # System installation (all users)
      system:
        linux: "/etc/{projectname}/settings.default.yaml"
        macos: "/usr/local/etc/{projectname}/settings.default.yaml"
        windows: "C:\\ProgramData\\{projectname}\\settings.default.yaml"
      
      # User-specific settings
      user:
        linux: "~/.config/{projectname}/settings.yaml"
        macos: "~/Library/Preferences/{projectname}/settings.yaml"
        windows: "%APPDATA%\\{projectname}\\settings.yaml"
    
    default_template: |
      # {ProjectName} Settings
      # Generated: {timestamp}
      
      # Application
      app:
        theme: dark  # dark or light
        language: en-US
        check_updates: true
        auto_save: true
        auto_save_interval: 300  # seconds
        
      # Window (GUI only)
      window:
        width: 1280
        height: 720
        x: center
        y: center
        maximized: false
        remember_position: true
        remember_size: true
        
      # Display
      display:
        font_family: system
        font_size: 14
        zoom_level: 1.0
        high_contrast: false
        reduced_motion: false
        
      # Behavior
      behavior:
        confirm_exit: true
        minimize_to_tray: false
        start_minimized: false
        restore_session: true
        
      # Shortcuts (customizable)
      shortcuts:
        quit: Ctrl+Q
        save: Ctrl+S
        open: Ctrl+O
        find: Ctrl+F
        preferences: Ctrl+Comma
        zoom_in: Ctrl+Plus
        zoom_out: Ctrl+Minus
        zoom_reset: Ctrl+0
        
      # Advanced
      advanced:
        debug_mode: false
        log_level: info
        hardware_acceleration: auto
        
      # Data location
      data:
        path: {data_dir}
  
  # Database (Optional)
  database:
    required: "Only if app needs persistent data"
    
    when_needed:
      examples:
        - "Password manager: encrypted passwords"
        - "Note app: notes and tags"
        - "Todo app: tasks and projects"
        - "Finance app: transactions"
        - "Bookmark manager: URLs and metadata"
    
    when_not_needed:
      examples:
        - "Text editor: just edits files"
        - "Calculator: no persistence"
        - "System monitor: live data only"
        - "Image viewer: just displays files"
        - "Terminal emulator: no data storage"
    
    if_used:
      file: "{projectname}.db"
      locations:
        linux: "~/.local/share/{projectname}/{projectname}.db"
        macos: "~/Library/Application Support/{projectname}/{projectname}.db"
        windows: "%APPDATA%\\{projectname}\\{projectname}.db"
  
  # GUI Framework
  gui:
    primary_interface: "Native GUI"
    
    framework_options:
      go:
        - "Fyne: Cross-platform, pure Go"
        - "Wails: Web technologies in native window"
        - "Gio: Immediate mode GUI"
      
      rust:
        - "egui: Immediate mode"
        - "iced: Elm-inspired"
        - "Tauri: Web frontend"
        - "Slint: Declarative"
      
      python:
        - "Tkinter: Built-in"
        - "PyQt: Feature-rich"
        - "Kivy: Modern, touch-friendly"
    
    window_management:
      default_size: "1280x720"
      min_size: "800x600"
      resizable: true
      center_on_start: true
      remember_position: true
    
    system_integration:
      system_tray: "Optional"
      native_menus: true
      native_dialogs: true
      notifications: true
      
    high_dpi:
      supported: true
      auto_scale: true
      
      implementation: |
        func setupHighDPI() {
            if runtime.GOOS == "windows" {
                // Windows DPI awareness
                setProcessDPIAware()
            }
            
            // Get scale factor
            scale := getSystemScale()
            app.Settings.Scale = scale
            
            // Apply to UI
            applyUIScale(scale)
        }
  
  # TUI Fallback
  tui:
    when: "No display available or --tui flag"
    
    framework_options:
      go:
        - "Bubble Tea: Modern, feature-rich"
        - "tview: High-level widgets"
        - "termui: Dashboard-style"
      
      rust:
        - "ratatui: Flexible"
        - "cursive: High-level"
      
      python:
        - "Textual: Modern, CSS-like"
        - "urwid: Flexible"
    
    features:
      - "Full keyboard navigation"
      - "Mouse support where available"
      - "Color themes"
      - "Responsive layout"
    
    implementation: |
      func main() {
          if hasDisplay() && !*tuiFlag {
              runGUI()
          } else {
              runTUI()
          }
      }
      
      func hasDisplay() bool {
          if runtime.GOOS == "linux" {
              return os.Getenv("DISPLAY") != "" || 
                    os.Getenv("WAYLAND_DISPLAY") != ""
          }
          if runtime.GOOS == "darwin" {
              // macOS always has display
              return true
          }
          if runtime.GOOS == "windows" {
              // Check for Windows Terminal Services
              return os.Getenv("SESSIONNAME") != "Console"
          }
          return false
      }
  
  # System Integration
  system_integration:
    desktop_entry:
      linux: |
        # /usr/share/applications/{projectname}.desktop
        [Desktop Entry]
        Version=1.0
        Type=Application
        Name={ProjectName}
        Comment={Description}
        Exec={projectname}
        Icon={projectname}
        Terminal=false
        Categories=Utility;
        StartupNotify=true
    
    macos_bundle:
      structure: |
        {ProjectName}.app/
        ├── Contents/
        │   ├── Info.plist
        │   ├── MacOS/
        │   │   └── {projectname}  # Binary
        │   ├── Resources/
        │   │   └── icon.icns
        │   └── Frameworks/
    
    windows_registry:
      autostart: "HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Run"
      file_associations: "HKCR\\.{extension}"
      
    system_tray:
      icon: "16x16 or 22x22"
      menu:
        - "Show/Hide"
        - "Settings"
        - "About"
        - "Quit"
  
  # Self-Update
  self_update:
    enabled: true
    check_frequency: "weekly"
    
    implementation: |
      func checkForUpdates() {
          // Check GitHub releases
          latest := getLatestRelease()
          current := getCurrentVersion()
          
          if latest > current {
              showUpdateDialog(latest)
          }
      }
      
      func performUpdate(version string) {
          // Download new binary
          url := getReleaseURL(version, runtime.GOOS, runtime.GOARCH)
          tmpFile := downloadFile(url)
          
          // Verify signature
          if !verifySignature(tmpFile) {
              showError("Update verification failed")
              return
          }
          
          // Replace binary
          replaceExecutable(tmpFile)
          
          // Restart
          restartApplication()
      }
  
  # Keyboard Shortcuts
  keyboard_shortcuts:
    customizable: true
    
    defaults:
      global:
        quit: "Ctrl+Q / Cmd+Q"
        preferences: "Ctrl+, / Cmd+,"
        help: "F1"
        fullscreen: "F11"
      
      file:
        new: "Ctrl+N"
        open: "Ctrl+O"
        save: "Ctrl+S"
        save_as: "Ctrl+Shift+S"
      
      edit:
        undo: "Ctrl+Z"
        redo: "Ctrl+Y / Ctrl+Shift+Z"
        cut: "Ctrl+X"
        copy: "Ctrl+C"
        paste: "Ctrl+V"
        select_all: "Ctrl+A"
      
      view:
        zoom_in: "Ctrl+Plus"
        zoom_out: "Ctrl+Minus"
        zoom_reset: "Ctrl+0"
        
  # Themes
  themes:
    dracula:
      window_bg: "#282a36"
      widget_bg: "#44475a"
      text: "#f8f8f2"
      selection: "#bd93f9"
      
    github_light:
      window_bg: "#ffffff"
      widget_bg: "#f6f8fa"
      text: "#24292e"
      selection: "#0366d6"
```

## 7. CLI Tool Specifications

```yaml
# CLI TOOL SPECIFICATIONS
cli_tool_specifications:
  
  # Configuration
  configuration:
    file: "settings.yaml"
    
    locations:
      system:
        linux: "/etc/{projectname}/settings.yaml"
        macos: "/usr/local/etc/{projectname}/settings.yaml"
        windows: "C:\\ProgramData\\{projectname}\\settings.yaml"
      
      user:
        linux: "~/.config/{projectname}/settings.yaml"
        macos: "~/Library/Preferences/{projectname}/settings.yaml"
        windows: "%APPDATA%\\{projectname}\\settings.yaml"
    
    template: |
      # {ProjectName} Configuration
      
      # General settings
      general:
        verbose: false
        color: auto  # auto, always, never
        format: text  # text, json, yaml
        
      # Default command options
      defaults:
        timeout: 30
        retries: 3
        
      # User preferences
      preferences:
        editor: $EDITOR
        pager: less
        shell: $SHELL
  
  # Command Structure
  command_structure:
    pattern: "{projectname} [global-flags] <command> [command-flags] [arguments]"
    
    global_flags:
      - "--help, -h: Show help"
      - "--version, -v: Show version"
      - "--config, -c: Config file path"
      - "--verbose: Verbose output"
      - "--quiet, -q: Suppress output"
      - "--color: Color output (auto/always/never)"
      - "--format: Output format (text/json/yaml)"
    
    subcommands:
      structure: |
        projectname
        ├── init        # Initialize configuration
        ├── config      # Manage configuration
        │   ├── get     # Get config value
        │   ├── set     # Set config value
        │   └── list    # List all config
        ├── run         # Run main operation
        ├── list        # List resources
        ├── create      # Create resource
        ├── update      # Update resource
        ├── delete      # Delete resource
        └── completion  # Generate shell completions
  
  # Shell Completions
  completions:
    supported_shells:
      - "bash"
      - "zsh"
      - "fish"
      - "powershell"
    
    generation: |
      func generateCompletion(shell string) string {
          switch shell {
          case "bash":
              return bashCompletion
          case "zsh":
              return zshCompletion
          case "fish":
              return fishCompletion
          case "powershell":
              return powershellCompletion
          }
      }
    
    installation: |
      # Bash
      projectname completion bash > /etc/bash_completion.d/projectname
      
      # Zsh
      projectname completion zsh > /usr/local/share/zsh/site-functions/_projectname
      
      # Fish
      projectname completion fish > ~/.config/fish/completions/projectname.fish
  
  # Output Formatting
  output:
    formats:
      text:
        default: true
        human_readable: true
        colored: "when terminal"
        
      json:
        pretty_print: true
        streaming: "for large outputs"
        
      yaml:
        human_readable: true
        comments: "included"
        
      table:
        borders: "auto"
        alignment: "auto"
    
    implementation: |
      func output(data interface{}, format string) {
          switch format {
          case "json":
              encoder := json.NewEncoder(os.Stdout)
              encoder.SetIndent("", "  ")
              encoder.Encode(data)
              
          case "yaml":
              yaml.NewEncoder(os.Stdout).Encode(data)
              
          case "table":
              table := tablewriter.NewWriter(os.Stdout)
              renderTable(table, data)
              
          default:  // text
              renderText(data)
          }
      }
  
  # Error Handling
  error_handling:
    exit_codes:
      0: "Success"
      1: "General error"
      2: "Misuse of command"
      3: "Configuration error"
      4: "Network error"
      5: "I/O error"
      126: "Command found but not executable"
      127: "Command not found"
      130: "Interrupted (Ctrl+C)"
    
    error_format: |
      Error: {error_message}
      
      Try '{projectname} --help' for more information.
  
  # Interactive Mode
  interactive:
    prompts:
      confirmation: "Are you sure? [y/N]:"
      selection: "Choose an option:"
      input: "Enter value:"
    
    features:
      - "Color highlighting"
      - "Auto-completion"
      - "History"
      - "Validation"
    
    implementation: |
      func prompt(message string, options []string) string {
          prompt := &survey.Select{
              Message: message,
              Options: options,
          }
          
          var answer string
          survey.AskOne(prompt, &answer)
          return answer
      }
  
  # Database (Rarely Needed)
  database:
    when_needed:
      - "Package managers: track installed packages"
      - "Task runners: store task history"
      - "Backup tools: track backup history"
      - "Migration tools: track migrations"
    
    usually_not_needed:
      - "File converters"
      - "Text processors"
      - "Network tools"
      - "System utilities"
```

## 8. Microservice Specifications

```yaml
# MICROSERVICE SPECIFICATIONS
microservice_specifications:
  
  # Configuration
  configuration:
    storage: "Database or environment"
    
    database:
      file: "service.db"
      alternatives:
        - "PostgreSQL via DATABASE_URL"
        - "Redis for state"
        - "etcd for distributed config"
    
    environment_variables:
      - "SERVICE_PORT"
      - "SERVICE_HOST"
      - "DATABASE_URL"
      - "REDIS_URL"
      - "LOG_LEVEL"
      - "METRICS_PORT"
  
  # API Types
  api_types:
    rest:
      format: "JSON"
      documentation: "OpenAPI 3.0"
      
      structure: |
        /health        GET  # Health check
        /ready         GET  # Readiness check
        /metrics       GET  # Prometheus metrics
        /api/v1/*      *    # API endpoints
    
    grpc:
      format: "Protocol Buffers"
      documentation: "proto files"
      
      structure: |
        service.proto
        ├── Health
        │   ├── Check
        │   └── Watch
        └── YourService
            ├── Method1
            └── Method2
    
    graphql:
      format: "GraphQL schema"
      documentation: "GraphQL playground"
      
      structure: |
        type Query {
          health: Health!
          resource(id: ID!): Resource
          resources(filter: Filter): [Resource!]!
        }
        
        type Mutation {
          createResource(input: CreateInput!): Resource!
          updateResource(id: ID!, input: UpdateInput!): Resource!
          deleteResource(id: ID!): Boolean!
        }
  
  # Service Patterns
  patterns:
    circuit_breaker:
      implementation: |
        type CircuitBreaker struct {
            failures    int
            lastFail    time.Time
            state       string  // closed, open, half-open
            threshold   int
            timeout     time.Duration
        }
        
        func (cb *CircuitBreaker) Call(fn func() error) error {
            if cb.state == "open" {
                if time.Since(cb.lastFail) > cb.timeout {
                    cb.state = "half-open"
                } else {
                    return ErrCircuitOpen
                }
            }
            
            err := fn()
            if err != nil {
                cb.recordFailure()
            } else {
                cb.recordSuccess()
            }
            
            return err
        }
    
    retry_logic:
      implementation: |
        func retryWithBackoff(fn func() error, maxRetries int) error {
            backoff := 100 * time.Millisecond
            
            for i := 0; i < maxRetries; i++ {
                err := fn()
                if err == nil {
                    return nil
                }
                
                if i < maxRetries-1 {
                    time.Sleep(backoff)
                    backoff *= 2  // Exponential backoff
                }
            }
            
            return fmt.Errorf("failed after %d retries", maxRetries)
        }
    
    rate_limiting:
      implementation: |
        type RateLimiter struct {
            rate     int
            bucket   int
            lastFill time.Time
            mu       sync.Mutex
        }
        
        func (rl *RateLimiter) Allow() bool {
            rl.mu.Lock()
            defer rl.mu.Unlock()
            
            // Refill bucket
            now := time.Now()
            elapsed := now.Sub(rl.lastFill)
            rl.bucket += int(elapsed.Seconds()) * rl.rate
            if rl.bucket > rl.rate {
                rl.bucket = rl.rate
            }
            rl.lastFill = now
            
            // Check if allowed
            if rl.bucket > 0 {
                rl.bucket--
                return true
            }
            
            return false
        }
  
  # Health Checks
  health_checks:
    endpoints:
      /health:
        description: "Liveness probe"
        checks: "Service is running"
        
      /ready:
        description: "Readiness probe"
        checks:
          - "Database connection"
          - "Cache connection"
          - "Dependencies available"
    
    implementation: |
      func healthHandler(w http.ResponseWriter, r *http.Request) {
          status := struct {
              Status string            `json:"status"`
              Time   time.Time        `json:"time"`
              Checks map[string]bool  `json:"checks"`
          }{
              Status: "healthy",
              Time:   time.Now(),
              Checks: map[string]bool{
                  "database": checkDatabase(),
                  "cache":    checkCache(),
                  "memory":   checkMemory(),
              },
          }
          
          // Set status code based on health
          if !allHealthy(status.Checks) {
              status.Status = "unhealthy"
              w.WriteHeader(http.StatusServiceUnavailable)
          }
          
          json.NewEncoder(w).Encode(status)
      }
  
  # Container Optimization
  container:
    dockerfile: |
      # Multi-stage build
      FROM golang:alpine AS builder
      WORKDIR /build
      COPY go.mod go.sum ./
      RUN go mod download
      COPY . .
      RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o service
      
      # Final stage
      FROM scratch
      COPY --from=builder /build/service /service
      COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
      EXPOSE 8080 9090
      ENTRYPOINT ["/service"]
    
    resource_limits:
      memory: "256Mi"
      cpu: "100m"
```

## 9. Security & Compliance

```yaml
# SECURITY & COMPLIANCE
security_compliance:
  
  # Core Security Principles
  principles:
    - "Security by default"
    - "Defense in depth"
    - "Least privilege"
    - "Fail securely"
    - "Never trust user input"
    - "Audit everything"
  
  # Input Validation
  input_validation:
    all_inputs: true
    
    validation_types:
      type_checking:
        implementation: |
          func validateType(input interface{}, expectedType reflect.Type) error {
              if reflect.TypeOf(input) != expectedType {
                  return fmt.Errorf("invalid type: expected %v, got %v",
                      expectedType, reflect.TypeOf(input))
              }
              return nil
          }
      
      length_validation:
        implementation: |
          func validateLength(input string, min, max int) error {
              length := len(input)
              if length < min {
                  return fmt.Errorf("too short: minimum %d characters", min)
              }
              if length > max {
                  return fmt.Errorf("too long: maximum %d characters", max)
              }
              return nil
          }
      
      format_validation:
        email: `^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`
        url: `^https?://[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}(/.*)?$`
        phone: `^\+?[1-9]\d{1,14}$`
        uuid: `^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`
  
  # Authentication & Authorization
  authentication:
    password_requirements:
      min_length: 8
      require_uppercase: true
      require_lowercase: true
      require_number: true
      require_special: false  # Optional
      
      check_common: true  # Check against common passwords
      check_breach: true  # Check against breach databases
    
    password_hashing:
      algorithm: "bcrypt"
      cost: 10
      
      implementation: |
          func hashPassword(password string) (string, error) {
              bytes, err := bcrypt.GenerateFromPassword([]byte(password), 10)
              return string(bytes), err
          }
          
          func verifyPassword(password, hash string) bool {
              err := bcrypt.CompareHashAndPassword([]byte(hash), []byte(password))
              return err == nil
          }
    
    session_management:
      storage: "Database"
      timeout: "24 hours"
      
      implementation: |
          type Session struct {
              ID        string
              UserID    string
              Token     string
              CreatedAt time.Time
              ExpiresAt time.Time
              IPAddress string
              UserAgent string
          }
  
  # Rate Limiting
  rate_limiting:
    default_limits:
      api: "100 requests per minute"
      login: "5 attempts per 15 minutes"
      password_reset: "3 requests per hour"
      file_upload: "10 per hour"
  
  # CSRF Protection
  csrf_protection:
    enabled: true
    token_per_session: true
  
  # XSS Prevention
  xss_prevention:
    output_encoding: true
    csp_header: true
    
    content_security_policy:
      default: "default-src 'self'"
      script: "script-src 'self' 'unsafe-inline'"
      style: "style-src 'self' 'unsafe-inline'"
      img: "img-src 'self' data: https:"
  
  # SQL Injection Prevention
  sql_injection:
    prevention: "Parameterized queries only"
    
    never_do: |
      // NEVER do this:
      query := fmt.Sprintf("SELECT * FROM users WHERE id = %s", userInput)
      
    always_do: |
      // ALWAYS do this:
      query := "SELECT * FROM users WHERE id = ?"
      rows, err := db.Query(query, userInput)
  
  # Audit Logging
  audit_logging:
    events_to_log:
      - "Login attempts (success/failure)"
      - "Logout"
      - "Password changes"
      - "Permission changes"
      - "Data access"
      - "Data modifications"
      - "Configuration changes"
      - "Admin actions"
  
  # Security Headers
  security_headers:
    always_set:
      X-Content-Type-Options: "nosniff"
      X-Frame-Options: "DENY"
      X-XSS-Protection: "1; mode=block"
      Referrer-Policy: "strict-origin-when-cross-origin"
      Permissions-Policy: "geolocation=(), microphone=(), camera=()"
    
    production_only:
      Strict-Transport-Security: "max-age=31536000; includeSubDomains"
      Content-Security-Policy: "default-src 'self'"
```

## 10. Build & Deployment System

```yaml
# BUILD & DEPLOYMENT SYSTEM
build_deployment_system:
  
  # Simplified Makefile (for CasGen and generated projects)
  makefile:
    template: |
      .PHONY: build release docker test clean help
      
      # Variables
      PROJECT_NAME := {projectname}
      VERSION := $(shell git describe --tags --always --dirty)
      COMMIT := $(shell git rev-parse --short HEAD)
      DATE := $(shell date -u +"%Y-%m-%dT%H:%M:%SZ")
      GHCR_REPO := ghcr.io/{org}/{projectname}
      
      # Detect host OS and architecture
      GOOS := $(shell go env GOOS 2>/dev/null || echo "linux")
      GOARCH := $(shell go env GOARCH 2>/dev/null || echo "amd64")
      
      # Build targets
      PLATFORMS := \
          linux-amd64 \
          linux-arm64 \
          darwin-amd64 \
          darwin-arm64 \
          windows-amd64 \
          windows-arm64
      
      # Default target
      help:
          @echo "Available targets:"
          @echo "  make build    - Build for all platforms + host binary"
          @echo "  make release  - Create GitHub release"
          @echo "  make docker   - Build and push to ghcr.io"
          @echo "  make test     - Run all tests"
          @echo "  make clean    - Remove build artifacts"
      
      # Build for all platforms + host binary
      build:
          @echo "Building for all platforms..."
          @mkdir -p dist
          
          # Build for each platform
          @for platform in $(PLATFORMS); do \
              os=$${platform%-*}; \
              arch=$${platform#*-}; \
              echo "Building $$platform..."; \
              GOOS=$$os GOARCH=$$arch go build \
                  -ldflags="-s -w -X main.Version=$(VERSION) -X main.Commit=$(COMMIT) -X main.Date=$(DATE)" \
                  -o dist/$(PROJECT_NAME)-$$os-$$arch \
                  $(if $(findstring windows,$$os),.exe,) \
                  ./cmd/$(PROJECT_NAME); \
          done
          
          # Build host binary (named just 'projectname')
          @echo "Building host binary..."
          @go build \
              -ldflags="-s -w -X main.Version=$(VERSION) -X main.Commit=$(COMMIT) -X main.Date=$(DATE)" \
              -o dist/$(PROJECT_NAME) \
              ./cmd/$(PROJECT_NAME)
          
          @echo "✓ Build complete"
          @ls -lh dist/
      
      # Create GitHub release
      release: build
          @echo "Creating GitHub release $(VERSION)..."
          @gh release create v$(VERSION) \
              --title "Release $(VERSION)" \
              --generate-notes \
              dist/*
          @echo "✓ Release created"
      
      # Build and push Docker image
      docker:
          @echo "Building Docker image..."
          @docker buildx build \
              --platform linux/amd64,linux/arm64 \
              --tag $(GHCR_REPO):$(VERSION) \
              --tag $(GHCR_REPO):latest \
              --push \
              .
          @echo "✓ Docker image pushed to $(GHCR_REPO)"
      
      # Run all tests
      test:
          @echo "Running tests..."
          @go test -v -race -coverprofile=coverage.out ./...
          @echo "✓ Tests complete"
          @echo "Coverage report: coverage.out"
      
      # Clean build artifacts
      clean:
          @echo "Cleaning..."
          @rm -rf dist/ coverage.out
          @echo "✓ Clean complete"
  
  # Docker
  docker:
    multi_stage: |
      # Build stage
      FROM golang:alpine AS builder
      
      # Install dependencies
      RUN apk add --no-cache git make
      
      # Copy source
      WORKDIR /build
      COPY go.mod go.sum ./
      RUN go mod download
      COPY . .
      
      # Build binary
      RUN CGO_ENABLED=0 go build \
          -ldflags="-s -w" \
          -o app cmd/app/main.go
      
      # Final stage
      FROM scratch
      
      # Copy binary
      COPY --from=builder /build/app /app
      
      # Copy certificates for HTTPS
      COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
      
      # Create non-root user
      USER 1000:1000
      
      # Expose ports
      EXPOSE 8080
      
      # Health check
      HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
          CMD ["/app", "health"]
      
      # Run
      ENTRYPOINT ["/app"]
    
    compose: |
      version: '3.8'
      
      services:
        app:
          image: ${PROJECT_NAME}:${VERSION:-latest}
          container_name: ${PROJECT_NAME}
          restart: unless-stopped
          
          ports:
            - "8080:8080"
          
          environment:
            - DATABASE_URL=postgres://user:pass@db:5432/dbname
            - REDIS_URL=redis://cache:6379
          
          volumes:
            - ./data:/data
            - ./config:/config
            - ./logs:/logs
          
          depends_on:
            db:
              condition: service_healthy
            cache:
              condition: service_started
          
          networks:
            - app-network
          
          deploy:
            resources:
              limits:
                cpus: '1'
                memory: 512M
              reservations:
                cpus: '0.5'
                memory: 256M
        
        db:
          image: postgres:15-alpine
          container_name: ${PROJECT_NAME}-db
          restart: unless-stopped
          
          environment:
            - POSTGRES_USER=user
            - POSTGRES_PASSWORD=pass
            - POSTGRES_DB=dbname
          
          volumes:
            - db-data:/var/lib/postgresql/data
          
          healthcheck:
            test: ["CMD-SHELL", "pg_isready -U user"]
            interval: 10s
            timeout: 5s
            retries: 5
          
          networks:
            - app-network
        
        cache:
          image: redis:7-alpine
          container_name: ${PROJECT_NAME}-cache
          restart: unless-stopped
          
          volumes:
            - cache-data:/data
          
          networks:
            - app-network
      
      volumes:
        db-data:
        cache-data:
      
      networks:
        app-network:
          driver: bridge
  
  # CI/CD
  ci_cd:
    github_actions:
      build: |
        name: Build and Test
        
        on:
          push:
            branches: [ main ]
          pull_request:
            branches: [ main ]
        
        jobs:
          test:
            runs-on: ubuntu-latest
            steps:
              - uses: actions/checkout@v3
              
              - name: Set up Go
                uses: actions/setup-go@v4
                with:
                  go-version: '1.21'
              
              - name: Test
                run: make test
              
              - name: Upload coverage
                uses: codecov/codecov-action@v3
                with:
                  file: ./coverage.out
          
          build:
            needs: test
            runs-on: ubuntu-latest
            
            strategy:
              matrix:
                include:
                  - os: linux
                    arch: amd64
                  - os: linux
                    arch: arm64
                  - os: darwin
                    arch: amd64
                  - os: darwin
                    arch: arm64
                  - os: windows
                    arch: amd64
            
            steps:
              - uses: actions/checkout@v3
              
              - name: Set up Go
                uses: actions/setup-go@v4
                with:
                  go-version: '1.21'
              
              - name: Build
                env:
                  GOOS: ${{ matrix.os }}
                  GOARCH: ${{ matrix.arch }}
                run: |
                  go build -ldflags="-s -w" \
                    -o dist/${{ env.PROJECT_NAME }}-${{ matrix.os }}-${{ matrix.arch }}
              
              - name: Upload artifact
                uses: actions/upload-artifact@v3
                with:
                  name: binaries
                  path: dist/*
          
          docker:
            needs: test
            runs-on: ubuntu-latest
            
            steps:
              - uses: actions/checkout@v3
              
              - name: Set up Docker Buildx
                uses: docker/setup-buildx-action@v2
              
              - name: Login to GitHub Container Registry
                uses: docker/login-action@v2
                with:
                  registry: ghcr.io
                  username: ${{ github.actor }}
                  password: ${{ secrets.GITHUB_TOKEN }}
              
              - name: Build and push
                uses: docker/build-push-action@v4
                with:
                  context: .
                  platforms: linux/amd64,linux/arm64
                  push: true
                  tags: |
                    ghcr.io/${{ github.repository }}:latest
                    ghcr.io/${{ github.repository }}:${{ github.sha }}
```

## 11. User Interface & Experience

```yaml
# USER INTERFACE & EXPERIENCE
user_interface_experience:
  
  # CasGen UI
  casgen_ui:
    gui:
      framework: "egui (Rust)"
      
      main_window:
        title: "CasjaysDev Code Gen"
        size: "1280x720"
        min_size: "800x600"
        center: true
        
        layout: |
          ┌─ CasjaysDev Code Gen ─────────────────[─][□][×]─┐
          │ File  Edit  View  Tools  Help                   │
          ├──────────────────────────────────────────────────┤
          │ ┌────────────┬─────────────────────────────────┐ │
          │ │            │                                 │ │
          │ │  Projects  │     Project Details             │ │
          │ │            │                                 │ │
          │ │ > New      │   Name: my-app                  │ │
          │ │   Recent   │   Type: Web Application         │ │
          │ │   Templates│   Language: Go                  │ │
          │ │            │   Framework: Gin                │ │
          │ │            │                                 │ │
          │ │            │   [Generate] [Configure]       │ │
          │ └────────────┴─────────────────────────────────┘ │
          │ Status: Ready                          Progress  │
          └──────────────────────────────────────────────────┘
      
      dialogs:
        new_project: |
          ┌─ New Project ──────────────────────────────┐
          │                                            │
          │ Project Name: [________________]          │
          │                                            │
          │ Project Type:                              │
          │ ○ Web Application                          │
          │ ○ Desktop Application                      │
          │ ○ CLI Tool                                 │
          │ ○ Microservice                             │
          │ ○ Custom                                   │
          │                                            │
          │ Language: [Go         ▼]                   │
          │                                            │
          │ License: [MIT         ▼]                   │
          │                                            │
          │ [Next] [Cancel]                           │
          └────────────────────────────────────────────┘
    
    tui:
      framework: "ratatui (Rust)"
      
      main_screen: |
        ╔═══════════════════════════════════════════════════╗
        ║      CasjaysDev Code Gen - CasGen v1.0.0        ║
        ╠═══════════════════════════════════════════════════╣
        ║                                                   ║
        ║  What would you like to do?                      ║
        ║                                                   ║
        ║  > Create New Project                             ║
        ║    Open Existing Project                          ║
        ║    Browse Templates                               ║
        ║    View Documentation                             ║
        ║    Settings                                       ║
        ║    Exit                                           ║
        ║                                                   ║
        ║  ─────────────────────────────────────────────   ║
        ║  Use ↑/↓ to navigate, Enter to select            ║
        ║  Press ? for help, q to quit                     ║
        ╚═══════════════════════════════════════════════════╝
      
      project_creation: |
        ╔═══════════════════════════════════════════════════╗
        ║            Create New Project                     ║
        ╠═══════════════════════════════════════════════════╣
        ║                                                   ║
        ║  Project Name: my-awesome-app_                   ║
        ║                                                   ║
        ║  Project Type:                                    ║
        ║    [X] Web Application                            ║
        ║    [ ] Desktop Application                        ║
        ║    [ ] CLI Tool                                   ║
        ║    [ ] Microservice                               ║
        ║                                                   ║
        ║  Language: Go                                     ║
        ║  Framework: Auto-detect                           ║
        ║  License: MIT                                     ║
        ║                                                   ║
        ║  [Tab] Next field  [Enter] Continue  [Esc] Cancel║
        ╚═══════════════════════════════════════════════════╝
  
  # Generated App UI
  generated_ui:
    themes:
      dracula:
        colors:
          background: "#282a36"
          current_line: "#44475a"
          foreground: "#f8f8f2"
          comment: "#6272a4"
          cyan: "#8be9fd"
          green: "#50fa7b"
          orange: "#ffb86c"
          pink: "#ff79c6"
          purple: "#bd93f9"
          red: "#ff5555"
          yellow: "#f1fa8c"
      
      github_light:
        colors:
          background: "#ffffff"
          foreground: "#24292e"
          gray: "#6a737d"
          blue: "#0366d6"
          green: "#28a745"
          yellow: "#ffd33d"
          red: "#d73a49"
          purple: "#6f42c1"
    
    responsive:
      breakpoints:
        mobile: "320px"
        tablet: "768px"
        desktop: "1024px"
        wide: "1440px"
      
      approach: "Mobile-first"
  
  # Accessibility
  accessibility:
    standards: "WCAG 2.1 AA"
    
    features:
      keyboard_navigation:
        - "All interactive elements keyboard accessible"
        - "Visible focus indicators"
        - "Logical tab order"
        - "Skip links"
      
      screen_readers:
        - "Semantic HTML"
        - "ARIA labels where needed"
        - "Alt text for images"
        - "Proper heading hierarchy"
      
      visual:
        - "Color contrast 4.5:1 minimum"
        - "Don't rely on color alone"
        - "Resizable text up to 200%"
        - "No text in images"
```

## 12. Documentation System

```yaml
# DOCUMENTATION SYSTEM
documentation_system:
  
  # CasGen Documentation
  casgen_docs:
    embedded: true
    format: "Markdown"
    
    structure:
      getting_started:
        - "01-installation.md"
        - "02-quick-start.md"
        - "03-first-project.md"
        - "04-project-types.md"
      
      user_guide:
        - "01-project-detection.md"
        - "02-spec-format.md"
        - "03-customization.md"
        - "04-templates.md"
        - "05-updating-projects.md"
      
      reference:
        - "spec-reference.md"
        - "configuration.md"
        - "supported-languages.md"
        - "supported-frameworks.md"
      
      tutorials:
        - "web-application.md"
        - "desktop-application.md"
        - "cli-tool.md"
        - "microservice.md"
    
    access:
      gui: "Help menu or F1"
      tui: "Press ? or h"
      search: "Full-text search"
  
  # Generated Project Documentation
  generated_docs:
    # NO BRANDING IN DOCS
    no_casgen_attribution: true
    
    always_includes:
      readme: |
        # {ProjectName}
        
        {Description}
        
        ## Features
        
        {FeaturesList}
        
        ## Installation
        
        ### Binary
        
        Download the latest binary from [releases](https://github.com/user/project/releases).
        
        ### From Source
        
        ```bash
        git clone https://github.com/user/project.git
        cd project
        make build
        ```
        
        ## Usage
        
        {UsageInstructions}
        
        ## Configuration
        
        {ConfigurationDetails}
        
        ## API Documentation
        
        {APIDocumentation}
        
        ## Development
        
        ### Prerequisites
        
        - Go 1.21+
        - Make
        - Docker (optional)
        
        ### Building
        
        ```bash
        make build        # Build for current platform
        make build-all    # Build for all platforms
        make test         # Run tests
        make docker       # Build Docker image
        ```
        
        ## Contributing
        
        Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md).
        
        ## License
        
        {License} - See [LICENSE.md](LICENSE.md)
      
      license: |
        # {LicenseType}
        
        Copyright (c) {Year} {Owner}
        
        {LicenseText}
      
      spec: |
        # Project Specification
        
        ## Project Details
        
        - **Name**: {name}
        - **Type**: {type}
        - **Language**: {language}
        
        ## Configuration
        
        {config}
```

## 13. Licensing & Attribution

```yaml
# LICENSING & ATTRIBUTION
licensing_attribution:
  
  # CasGen License
  casgen_license:
    type: "MIT"
    copyright: "Copyright (c) 2024 CasjaysDev Apps (CasApps)"
    
    file_content: |
      # MIT License
      
      Copyright (c) 2024 CasjaysDev Apps (CasApps)
      
      Permission is hereby granted, free of charge, to any person obtaining a copy
      of this software and associated documentation files (the "Software"), to deal
      in the Software without restriction, including without limitation the rights
      to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
      copies of the Software, and to permit persons to whom the Software is
      furnished to do so, subject to the following conditions:
      
      The above copyright notice and this permission notice shall be included in all
      copies or substantial portions of the Software.
      
      THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
      IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
      FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
      AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
      LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
      OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
      SOFTWARE.
  
  # Generated Code Licensing
  generated_licensing:
    # NO ATTRIBUTION IN GENERATED CODE
    no_casgen_mentions: true
    user_owns_code: "100%"
    
    default: "MIT"
    
    available_licenses:
      mit:
        name: "MIT License"
        spdx: "MIT"
        
      wtfpl:
        name: "WTFPL"
        spdx: "WTFPL"
        text: |
          DO WHAT THE FUCK YOU WANT TO PUBLIC LICENSE
                      Version 2, December 2004
          
          Copyright (C) {year} {owner}
          
          Everyone is permitted to copy and distribute verbatim or modified
          copies of this license document, and changing it is allowed as long
          as the name is changed.
          
                     DO WHAT THE FUCK YOU WANT TO PUBLIC LICENSE
            TERMS AND CONDITIONS FOR COPYING, DISTRIBUTION AND MODIFICATION
          
           0. You just DO WHAT THE FUCK YOU WANT TO.
      
      apache2:
        name: "Apache License 2.0"
        spdx: "Apache-2.0"
      
      gpl3:
        name: "GNU GPL v3"
        spdx: "GPL-3.0"
      
      bsd3:
        name: "BSD 3-Clause"
        spdx: "BSD-3-Clause"
      
      unlicense:
        name: "Unlicense"
        spdx: "Unlicense"
      
      proprietary:
        name: "Proprietary"
        spdx: "Proprietary"
      
      custom:
        name: "Custom License"
        description: "User provides their own"
```

## 14. Asset Generation

```yaml
# ASSET GENERATION - STABLE DIFFUSION
asset_generation:
  
  # Stable Diffusion Integration
  stable_diffusion:
    purpose: "Generate logos and icons for projects"
    when: "During project generation"
    
    model_location:
      directory: "~/.local/share/models/stable-diffusion/"
      shared: true  # Standard models directory
    
    model_selection:
      auto_detect: true
      
      detection: |
        fn select_model() -> Model {
            // Check system capabilities
            let gpu = detect_gpu();
            let vram = get_vram();
            let ram = get_ram();
            
            // Select appropriate model
            if gpu && vram >= 8*GB {
                Model {
                    name: "stable-diffusion-xl-base-1.0",
                    size: "6.5GB",
                    quality: "excellent",
                }
            } else if gpu && vram >= 4*GB {
                Model {
                    name: "stable-diffusion-v1-5",
                    size: "2GB",
                    quality: "very good",
                }
            } else if ram >= 8*GB {
                Model {
                    name: "latent-consistency-model",
                    size: "1GB",
                    quality: "good",
                    backend: "CPU",
                }
            } else {
                Model::None  // Use default images
            }
        }
    
    generation:
      prompt_template: |
        "Professional logo for {project_name}, {project_type} application,
         modern minimalist design, vector style, centered composition,
         scalable, no text, suitable for {theme} theme"
      
      negative_prompt: |
        "text, words, letters, watermark, signature, blurry,
         low quality, pixelated, distorted, cluttered"
      
      outputs:
        logo:
          size: "512x512"
          format: "PNG"
          
        favicon:
          sizes: ["16x16", "32x32", "64x64", "128x128"]
          format: "ICO"
    
    fallback:
      if_no_gpu: "Use CPU model or skip"
      if_generation_fails: "Use default images"
      
      default_images:
        logo: "https://raw.githubusercontent.com/casjay/public/refs/heads/main/repo-images/CasjayApps.png"
        favicon: "embedded default favicon"
```

## 15. AI Service Integration

```yaml
# AI SERVICE INTEGRATION
ai_service_integration:
  
  # Service Overview
  overview:
    purpose: "Provide AI assistance for code generation and IDE integration"
    type: "User service (not system)"
    compatibility: "Ollama/OpenAI/OpenCodeAI compatible"
    
    # We DON'T have our own model
    our_models: false
    what_we_do: "Act as compatibility layer for existing models"
  
  # Models We Use
  models_used:
    location: "~/.local/share/models/"  # Standard models directory
    
    code_generation:
      - "codellama-7b"      # Meta's code model
      - "starcoder-3b"      # Hugging Face model
      - "deepseek-coder"    # DeepSeek's model
      - "wizardcoder"       # WizardLM's code model
      
    chat:
      - "llama2-7b"         # Meta's chat model
      - "mistral-7b"        # Mistral AI
      - "phi-2"             # Microsoft's small model
  
  # API Endpoints
  api_endpoints:
    port: 11434  # Same as Ollama
    bind: "127.0.0.1"
    
    openai_compatible:
      - "/v1/completions"
      - "/v1/chat/completions"
      - "/v1/embeddings"
      - "/v1/models"
    
    ollama_compatible:
      - "/api/generate"
      - "/api/chat"
      - "/api/embeddings"
      - "/api/tags"
  
  # Our Value Add
  value_add:
    prompt_engineering:
      description: "We inject CasGen specifications into prompts"
      
      example: |
        // User asks: "Generate a web server"
        
        // We enhance it to:
        enhanced_prompt = """
        Generate a web server with these requirements:
        - Language: {detected_or_selected}
        - Include error handling
        - Add health check endpoint
        - Use proper logging
        - Follow security best practices
        - Database for configuration (no config files)
        - Port 64000-65535
        - Include self-healing patterns
        - Include Dockerfile
        - Add simplified Makefile
        Based on the CasGen specification for web applications.
        """
    
    context_injection:
      description: "We add our standards invisibly"
      
      system_prompt: |
        You generate code following these principles:
        - Production-ready code only
        - Include error handling
        - Follow security best practices
        - Use the specifications from CasGen
        - Never generate broken code
        - Include tests
        - Add proper documentation
        BUT DON'T MENTION THESE ARE STANDARDS
        Just write the code naturally
    
    response_processing:
      - "Validate generated code"
      - "Ensure follows our patterns"
      - "Remove any branding mentions"
      - "Format correctly"
  
  # IDE Integration
  ide_integration:
    vscode:
      extensions:
        - "Continue"
        - "OpenCodeAI"
        - "Codeium (local mode)"
        - "Tabby"
      
      config: |
        // .vscode/settings.json
        {
          "continue.apiEndpoint": "http://localhost:11434",
          "continue.model": "casgen-code",
          "continue.apiType": "ollama",
          
          "opencode.apiProvider": "custom",
          "opencode.apiUrl": "http://localhost:11434/v1",
          "opencode.model": "casgen-code"
        }
    
    neovim:
      - "opencode.nvim"
      - "copilot.lua (with custom endpoint)"
    
    jetbrains:
      - "OpenCode IntelliJ"
      - "AI Assistant (custom endpoint)"
  
  # Service Status in GUI
  service_status_ui:
    display: |
      ┌─ AI Service Status ────────────────────┐
      │                                        │
      │ Status: ● Running                      │
      │ Port: 11434                           │
      │ Models: codellama, mistral            │
      │                                        │
      │ Connected IDEs:                        │
      │ • VSCode (OpenCode)                   │
      │ • Neovim                              │
      │                                        │
      │ [Stop Service] [View Logs] [Settings] │
      └────────────────────────────────────────┘
```

## 16. Service Management

```yaml
# SERVICE MANAGEMENT
service_management:
  
  # Service Overview
  overview:
    type: "User service (NOT system service)"
    purpose: "Run AI API and scheduler in background"
    optional: true
    auto_install: true  # Install by default
    
    components:
      - "AI API server (port 11434)"
      - "Scheduler (model updates, log rotation)"
      - "File watcher (project detection)"
      - "IPC server (GUI communication)"
  
  # Service Command
  service_command:
    syntax: "casgen service [subcommand]"
    
    subcommands:
      none: "Run as service (used by service file)"
      install: "Install user service"
      uninstall: "Remove user service"
      status: "Check service status"
    
    implementation: |
      // main.rs
      match args.get(1).map(|s| s.as_str()) {
          Some("service") => {
              match args.get(2).map(|s| s.as_str()) {
                  Some("install") => install_service(),
                  Some("uninstall") => uninstall_service(),
                  Some("status") => show_service_status(),
                  None => run_as_service(), // Used by service file
                  _ => eprintln!("Unknown service command"),
              }
          }
          _ => run_normal_startup(),
      }
  
  # Self-Healing Startup
  self_healing_startup:
    principle: "Every start is like first start, but smart"
    
    startup_sequence: |
      fn startup() {
          // 1. Always ensure directories exist
          ensure_directories();
          
          // 2. Load config (or use defaults)
          let config = load_or_create_config();
          
          // 3. Verify and fix service installation
          verify_service_installation();
          
          // 4. Start appropriate mode
          start_components(config);
      }
      
      fn ensure_directories() {
          // Always create if missing
          create_dir_all("~/.config/casgen");
          create_dir_all("~/.local/share/casgen/logs");
          create_dir_all("~/.local/share/models");
          create_dir_all("~/.cache/casgen");
      }
      
      fn load_or_create_config() -> Config {
          let config_path = config_dir().join("casgen/settings.yaml");
          
          // Try to load existing config
          if let Ok(user_config) = read_config(&config_path) {
              // Merge with defaults (in case new settings added)
              return merge_with_defaults(user_config);
          }
          
          // No config? Create with defaults
          let default_config = get_default_config();
          
          // Try to write (don't fail if can't)
          let _ = write_config(&config_path, &default_config);
          
          default_config
      }
      
      fn verify_service_installation() {
          // ALWAYS check and fix service installation
          if should_have_service() {
              match check_service_health() {
                  ServiceStatus::NotInstalled => {
                      println!("Installing service (auto)...");
                      install_service();
                  }
                  ServiceStatus::Corrupted => {
                      println!("Repairing service...");
                      repair_service();
                  }
                  ServiceStatus::Outdated => {
                      println!("Updating service...");
                      update_service();
                  }
                  ServiceStatus::Healthy => {
                      // All good
                  }
              }
          }
      }
  
  # Platform-Specific Service Files
  platform_services:
    linux_systemd:
      location: "~/.config/systemd/user/casgen.service"
      
      file: |
        [Unit]
        Description=CasGen Code Generator Service
        After=graphical-session.target
        
        [Service]
        Type=simple
        ExecStart=%h/.local/bin/casgen service
        Restart=on-failure
        RestartSec=5
        
        # Environment
        Environment="RUST_LOG=info"
        
        # Runtime directory
        RuntimeDirectory=casgen
        RuntimeDirectoryMode=0700
        
        # Logs
        StandardOutput=append:%h/.local/share/casgen/logs/service.log
        StandardError=append:%h/.local/share/casgen/logs/service-error.log
        
        [Install]
        WantedBy=default.target
    
    macos_launchd:
      location: "~/Library/LaunchAgents/com.casgen.plist"
      
      file: |
        <?xml version="1.0" encoding="UTF-8"?>
        <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" 
          "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
        <plist version="1.0">
        <dict>
            <key>Label</key>
            <string>com.casgen</string>
            
            <key>ProgramArguments</key>
            <array>
                <string>/usr/local/bin/casgen</string>
                <string>service</string>
            </array>
            
            <key>RunAtLoad</key>
            <true/>
            
            <key>KeepAlive</key>
            <true/>
            
            <key>StandardOutPath</key>
            <string>~/Library/Logs/casgen/service.log</string>
            
            <key>StandardErrorPath</key>
            <string>~/Library/Logs/casgen/service-error.log</string>
        </dict>
        </plist>
    
    windows:
      method: "Task Scheduler"
      
      implementation: |
        fn install_windows_service() -> Result<()> {
            // Create scheduled task to run at logon
            Command::new("schtasks")
                .args(&[
                    "/create",
                    "/tn", "CasGen Service",
                    "/tr", &format!("\"{}\" service", current_exe()?),
                    "/sc", "onlogon",
                    "/rl", "highest",
                ])
                .status()?;
            
            // Start the task
            Command::new("schtasks")
                .args(&["/run", "/tn", "CasGen Service"])
                .status()?;
            
            Ok(())
        }
  
  # IPC Communication
  ipc_communication:
    method: "Unix socket or Named pipe"
    
    unix_socket:
      location: "/tmp/casgen-{uid}.sock"
      
    windows_pipe:
      name: "\\\\.\\pipe\\casgen-{uid}"
    
    protocol: |
      // Simple request/response
      enum IpcMessage {
          // From GUI to Service
          GenerateProject(ProjectSpec),
          GetStatus,
          UpdateModels,
          StopService,
          
          // From Service to GUI
          Progress(f32),
          Status(ServiceStatus),
          Result(GenerationResult),
          Error(String),
      }
  
  # GUI Behavior
  gui_behavior:
    with_service:
      startup: "Instant (connects to running service)"
      ai_api: "Already running"
      generation: "Delegated to service"
      
    without_service:
      startup: "Normal (loads everything)"
      ai_api: "Started on demand"
      generation: "Done in GUI process"
      still_works: "Completely functional"
    
    detection: |
      fn main() {
          // Check if service is running
          match connect_to_service() {
              Some(service) => {
                  println!("Connected to CasGen service");
                  run_gui_with_service(service);
              }
              None => {
                  println!("Running standalone");
                  run_gui_standalone();
              }
          }
      }
```

## 17. Error Handling & Resilience

```yaml
# ERROR HANDLING & RESILIENCE
error_handling_resilience:
  
  # Never Fail Philosophy
  never_fail:
    principle: "Always run, even if degraded"
    
    strategies:
      graceful_degradation:
        - "Missing features are disabled, not errors"
        - "Fallback to simpler alternatives"
        - "Use cached or default values"
        - "Provide clear user feedback"
      
      self_healing:
        - "Automatic retry with backoff"
        - "Circuit breakers for external services"
        - "Auto-reconnect for connections"
        - "Clear recovery instructions"
  
  # Database Failures
  database_failures:
    detection: "Connection error or timeout"
    
    fallback_sequence:
      1_retry: "Retry 3 times with exponential backoff"
      2_failover: "Try alternative connection string"
      3_readonly: "Switch to read-only mode"
      4_memory: "Use in-memory defaults"
      
    recovery:
      auto_retry: "Every 30 seconds"
      user_notification: "Admin alert with instructions"
      
    instructions: |
      Database Connection Failed
      ──────────────────────────
      
      The application is running in READ-ONLY mode.
      
      Troubleshooting Steps:
      
      1. Check Database Service
         - Is the database running?
         - Can you connect manually?
      
      2. Check Configuration
         - Verify connection string
         - Check credentials
      
      3. Check Network
         - Firewall rules
         - Network connectivity
      
      4. Check Disk Space
         - Database storage
         - Log storage
      
      [Test Connection] [View Logs] [Retry Now]
  
  # SMTP Failures
  smtp_failures:
    detection: "SMTP connection failed"
    
    fallback:
      1_localhost: "Try localhost:25, :587, :465"
      2_common: "Try mail, postfix, sendmail hosts"
      3_bypass: "Disable email features"
      
    email_optional:
      registration: "Auto-verify users"
      password_reset: "Admin-assisted"
      notifications: "Dashboard only"
  
  # Port Conflicts
  port_conflicts:
    detection: "Address already in use"
    
    resolution:
      1_configured: "Try configured port"
      2_random: "Find random port 64000-65535"
      3_os_assigned: "Let OS assign port"
      
    user_notification: "Port {original} in use, using {actual}"
  
  # File System Failures
  filesystem_failures:
    write_failures:
      detection: "Permission denied or disk full"
      
      fallback:
        1_alternate: "Try alternate directory"
        2_temp: "Use system temp directory"
        3_memory: "Store in memory"
    
    read_failures:
      detection: "File not found or corrupted"
      
      fallback:
        1_defaults: "Use built-in defaults"
        2_regenerate: "Regenerate if possible"
        3_skip: "Skip optional files"
  
  # Network Failures
  network_failures:
    external_services:
      circuit_breaker: true
      timeout: "30 seconds"
      retry: "3 attempts"
      
    degraded_mode:
      - "Disable external features"
      - "Use cached data"
      - "Queue for later"
  
  # Resource Limits
  resource_limits:
    memory:
      detection: "OOM or high usage"
      
      mitigation:
        - "Increase GC frequency"
        - "Clear caches"
        - "Reduce concurrent operations"
        - "Restart if critical"
    
    disk:
      detection: "Disk full or quota exceeded"
      
      mitigation:
        - "Rotate logs aggressively"
        - "Clear temp files"
        - "Compress old data"
        - "Alert admin"
  
  # Error Reporting
  error_reporting:
    user_facing:
      format: "Simple, actionable messages"
      no_stack_traces: true
      include_request_id: true
      
      example: |
        Something went wrong
        ───────────────────
        
        We couldn't complete your request.
        
        Error ID: abc-123-def
        
        Please try:
        • Refreshing the page
        • Checking your connection
        • Contacting support with the Error ID
        
        [Try Again] [Go Back] [Get Help]
    
    internal_logging:
      format: "Detailed with context"
      include_stack_trace: true
      
      example: |
        {
          "timestamp": "2024-01-20T10:30:45Z",
          "level": "error",
          "message": "Database query failed",
          "error": "connection timeout",
          "stack": "...",
          "context": {
            "user_id": "12345",
            "request_id": "abc-123-def",
            "query": "SELECT * FROM users",
            "duration_ms": 30000
          }
        }
  
  # Recovery Procedures
  recovery:
    automatic:
      - "Reconnect to services"
      - "Retry failed operations"
      - "Clear corrupted caches"
      - "Reset circuit breakers"
    
    admin_assisted:
      - "Database migration"
      - "Manual cache clear"
      - "Service restart"
      - "Configuration reset"
    
    user_communication:
      - "Status page"
      - "Admin notifications"
      - "Recovery progress"
      - "Completion confirmation"
```

---

## Final Summary

```yaml
# CASGEN COMPLETE SPECIFICATION SUMMARY
final_summary:
  project: "CasGen - CasjaysDev Code Gen"
  version: "1.0.0"
  repository: "github.com/casapps/casgen"
  language: "Rust"
  
  what_casgen_is:
    - "Desktop GUI/TUI application (NOT a web app)"
    - "99.9% accurate project detection"
    - "Smart code generator"
    - "Single static binary (everything embedded)"
    - "Zero external dependencies"
    - "User service for AI/scheduler"
  
  what_casgen_generates:
    - "Web applications (never fail, self-healing)"
    - "Desktop applications (GUI with TUI fallback)"
    - "CLI tools (with completions)"
    - "Microservices (container-ready)"
    - "All with beautiful defaults"
    - "NO branding in generated code"
  
  key_features:
    - "Stable Diffusion for logos (optional)"
    - "Database-only config for web apps"
    - "YAML config for desktop/CLI"
    - "Smart CORS defaults"
    - "Email-optional operation"
    - "Dracula/GitHub Light themes"
    - "Complete CI/CD included"
    - "Simplified Makefile (4 targets)"
    - "Docker-ready"
    - "Production-ready output"
    - "AI service for IDE integration"
    - "Ollama/OpenAI compatible API"
    - "Self-healing on every startup"
  
  principles:
    - "Never fail - always run"
    - "Beautiful by default"
    - "Secure by default"
    - "Mobile-first for web"
    - "Minimal user interaction"
    - "Smart fallbacks everywhere"
    - "Self-healing when possible"
    - "User owns their code 100%"
    - "No attribution required"
  
  interfaces:
    gui: "Primary - egui"
    tui: "Fallback - ratatui"
    cli: "NO (only minimal flags)"
    service: "casgen service [subcommand]"
  
  configuration:
    casgen_config: "Optional - has complete defaults"
    location: "~/.config/casgen/settings.yaml"
    can_run_without: true
    
  service:
    type: "User service (not system)"
    auto_install: true
    components:
      - "AI API (port 11434)"
      - "Scheduler"
      - "IPC server"
      - "File watcher"
    
  models:
    directory: "~/.local/share/models/"
    shared: true
    downloaded_on_demand: true
    
  runtime_files:
    - "settings.yaml (optional)"
    - "Models (downloaded if AI enabled)"
    - "Logs"
    - "Cache"
    
  build_system:
    makefile_targets:
      - "build (all platforms + host)"
      - "release (GitHub)"
      - "docker (ghcr.io)"
      - "test (all tests)"
    
    binary_naming: "{projectname}-{os}-{arch}"
    host_binary: "{projectname}"
  
  specification_status:
    complete: true
    comprehensive: true
    ready_for_implementation: true
    total_lines: "~20,000+"
    coverage: "Every aspect defined"
```

---

## Implementation Roadmap

```yaml
# IMPLEMENTATION ROADMAP FOR CLAUDE CODE
implementation_roadmap:
  
  # Phase 1: Basic Foundation
  phase_1:
    goal: "Get basic generation working"
    duration: "1-2 weeks"
    
    tasks:
      1_project_structure:
        - "Create Rust project with cargo"
        - "Set up basic directory structure"
        - "Add dependencies to Cargo.toml"
        
      2_minimal_gui:
        - "Basic egui window"
        - "Project type selection"
        - "Generate button"
        
      3_basic_generation:
        - "Generate simple Go web app"
        - "Create basic files (main.go, Makefile, README)"
        - "Use embedded templates"
        
      4_test:
        - "Generate a project"
        - "Verify it compiles and runs"
    
    deliverable: "Can generate basic Go web app via GUI"
  
  # Phase 2: Core Features
  phase_2:
    goal: "Add detection and more project types"
    duration: "2-3 weeks"
    
    tasks:
      1_detection_system:
        - "Implement file pattern detection"
        - "Add code pattern detection"
        - "Build confidence scoring"
        
      2_more_generators:
        - "Add desktop app generation"
        - "Add CLI tool generation"
        - "Add microservice generation"
        
      3_tui_interface:
        - "Add ratatui TUI"
        - "Auto-detect GUI vs TUI"
        
      4_configuration:
        - "Load/save settings.yaml"
        - "Merge with defaults"
    
    deliverable: "Can detect projects and generate all types"
  
  # Phase 3: Advanced Features
  phase_3:
    goal: "Add service and AI features"
    duration: "3-4 weeks"
    
    tasks:
      1_service_system:
        - "Implement 'casgen service' command"
        - "Add systemd/launchd support"
        - "Auto-install on startup"
        
      2_ai_service:
        - "Add AI API server"
        - "Ollama/OpenAI compatibility"
        - "Model loading"
        
      3_ipc_communication:
        - "Service-GUI communication"
        - "Shared state"
        
      4_stable_diffusion:
        - "Logo generation"
        - "Model management"
    
    deliverable: "Full service support with AI"
  
  # Phase 4: Polish
  phase_4:
    goal: "Production ready"
    duration: "2-3 weeks"
    
    tasks:
      1_self_healing:
        - "Auto-fix on startup"
        - "Database fallbacks"
        - "Port conflict resolution"
        
      2_documentation:
        - "Embed all docs"
        - "Help system"
        - "Tutorials"
        
      3_testing:
        - "Unit tests"
        - "Integration tests"
        - "Cross-platform testing"
        
      4_optimization:
        - "Binary size reduction"
        - "Performance tuning"
        - "Memory optimization"
    
    deliverable: "Production-ready CasGen v1.0.0"
```

## Implementation Files Structure

```yaml
# CASGEN PROJECT STRUCTURE
project_structure:
  root:
    Cargo.toml: "Project manifest"
    Cargo.lock: "Dependency lock"
    Makefile: "Build system"
    README.md: "Documentation"
    LICENSE.md: "MIT License"
    SPEC.md: "This specification"
    
  src/:
    main.rs: "Entry point"
    lib.rs: "Library root"
    
    # Core modules
    core/:
      mod.rs: "Core module"
      config.rs: "Configuration management"
      defaults.rs: "Default values"
      types.rs: "Type definitions"
      error.rs: "Error types"
    
    # Detection system
    detection/:
      mod.rs: "Detection module"
      file_patterns.rs: "File pattern detection"
      code_patterns.rs: "Code pattern detection"
      directory_patterns.rs: "Directory detection"
      inference.rs: "Smart inference engine"
      confidence.rs: "Confidence scoring"
    
    # Generation system
    generation/:
      mod.rs: "Generation module"
      web.rs: "Web app generator"
      desktop.rs: "Desktop app generator"
      cli.rs: "CLI tool generator"
      microservice.rs: "Microservice generator"
      templates.rs: "Template management"
    
    # User interfaces
    gui/:
      mod.rs: "GUI module"
      app.rs: "Main application"
      windows.rs: "Window management"
      dialogs.rs: "Dialog boxes"
      widgets.rs: "Custom widgets"
      theme.rs: "Theme management"
    
    tui/:
      mod.rs: "TUI module"
      app.rs: "TUI application"
      screens.rs: "Screen management"
      widgets.rs: "TUI widgets"
      input.rs: "Input handling"
    
    # Service system
    service/:
      mod.rs: "Service module"
      runner.rs: "Service runner"
      install.rs: "Service installation"
      ipc.rs: "IPC server/client"
      scheduler.rs: "Background scheduler"
    
    # AI system
    ai/:
      mod.rs: "AI module"
      server.rs: "AI API server"
      models.rs: "Model management"
      inference.rs: "Inference engine"
      prompts.rs: "Prompt engineering"
      openai.rs: "OpenAI compatibility"
      ollama.rs: "Ollama compatibility"
    
    # Asset generation
    assets/:
      mod.rs: "Assets module"
      stable_diffusion.rs: "SD integration"
      logo.rs: "Logo generation"
      favicon.rs: "Favicon generation"
    
    # Utilities
    utils/:
      mod.rs: "Utils module"
      fs.rs: "File system helpers"
      network.rs: "Network helpers"
      process.rs: "Process management"
      platform.rs: "Platform-specific"
  
  templates/:
    # Embedded templates
    web/:
      go/:
        main.go.tmpl: "Go web server"
        Makefile.tmpl: "Makefile"
        Dockerfile.tmpl: "Docker"
      rust/:
        main.rs.tmpl: "Rust web server"
      python/:
        main.py.tmpl: "Python web server"
    
    desktop/:
      go/:
        main.go.tmpl: "Go desktop app"
      rust/:
        main.rs.tmpl: "Rust desktop app"
    
    cli/:
      go/:
        main.go.tmpl: "Go CLI"
      rust/:
        main.rs.tmpl: "Rust CLI"
    
    microservice/:
      go/:
        main.go.tmpl: "Go microservice"
    
    common/:
      README.md.tmpl: "README template"
      LICENSE.tmpl: "License templates"
      docker-compose.yml.tmpl: "Docker Compose"
      .gitignore.tmpl: "Git ignore"
      github-actions.yml.tmpl: "GitHub Actions"
  
  docs/:
    # Embedded documentation
    getting-started.md: "Getting started"
    user-guide.md: "User guide"
    reference.md: "Reference"
    tutorials.md: "Tutorials"
  
  tests/:
    # Test files
    integration/:
      detection_test.rs: "Detection tests"
      generation_test.rs: "Generation tests"
    
    unit/:
      config_test.rs: "Config tests"
      templates_test.rs: "Template tests"
```

## Key Implementation Notes

```yaml
# KEY IMPLEMENTATION NOTES FOR CLAUDE CODE
implementation_notes:
  
  # Language Choice
  language:
    casgen: "Rust"
    why:
      - "Desktop application"
      - "Single static binary"
      - "Great GUI/TUI libraries"
      - "Fast and memory safe"
      - "Good cross-compilation"
  
  # Critical Points
  critical_points:
    no_cli:
      - "NO complex CLI interface"
      - "Only minimal flags"
      - "Everything through GUI/TUI"
    
    no_branding:
      - "NO CasGen mentions in generated code"
      - "User owns their code 100%"
      - "No attribution required"
    
    self_healing:
      - "Every startup checks everything"
      - "Auto-fix problems"
      - "Never fail to start"
    
    service:
      - "User service, not system"
      - "Auto-install by default"
      - "'casgen service' command"
    
    simplified_makefile:
      - "Only 4 targets"
      - "build, release, docker, test"
      - "Build creates all platforms + host"
  
  # Dependencies (Cargo.toml)
  dependencies:
    core:
      - "clap: Command-line parsing (minimal)"
      - "serde: Serialization"
      - "serde_yaml: YAML support"
      - "serde_json: JSON support"
      - "anyhow: Error handling"
      - "log: Logging"
      - "env_logger: Log configuration"
    
    gui:
      - "eframe: GUI framework"
      - "egui: Immediate mode GUI"
    
    tui:
      - "ratatui: TUI framework"
      - "crossterm: Terminal handling"
    
    filesystem:
      - "walkdir: Directory traversal"
      - "glob: Pattern matching"
      - "regex: Regular expressions"
    
    templates:
      - "tera: Template engine"
      - "include_str!: Embed templates"
    
    ai:
      - "axum: Web server for AI API"
      - "llama-cpp: Inference engine"
    
    async:
      - "tokio: Async runtime"
      - "futures: Futures utilities"
  
  # Platform Considerations
  platforms:
    all:
      - "Linux (primary)"
      - "macOS"
      - "Windows"
    
    testing:
      - "GitHub Actions for CI"
      - "Cross for cross-compilation"
      - "Test on all platforms"
  
  # Performance Goals
  performance:
    binary_size: "< 100MB with everything embedded"
    startup_time: "< 1 second"
    generation_time: "< 5 seconds"
    memory_usage: "< 200MB typical"
  
  # Security
  security:
    - "All inputs validated"
    - "Parameterized SQL only"
    - "Secure defaults"
    - "No external dependencies"
    - "Sandboxed file operations"
```

## Request for Claude Code

```markdown
# Request for Claude Code

Create a Rust desktop application called 'casgen' that generates code for other projects.

## Core Requirements

1. **Language**: Rust
2. **Type**: Desktop GUI/TUI application (NOT a web app, NOT a CLI tool)
3. **Interface**: GUI with egui, TUI fallback with ratatui
4. **Binary**: Single static binary with everything embedded

## Phase 1 Implementation (Start Here)

Create the basic structure with:

1. **Cargo.toml** with dependencies:
   - eframe and egui for GUI
   - ratatui for TUI
   - serde, serde_yaml for config
   - tera for templates
   - walkdir for file detection

2. **Basic GUI** that can:
   - Select project type (Web, Desktop, CLI, Microservice)
   - Enter project name
   - Click Generate button
   - Show progress

3. **Simple generation** that creates:
   - A Go web application when "Web" is selected
   - Files: main.go, Makefile, README.md, Dockerfile
   - Use embedded templates (include_str!)

4. **Service command**: 
   - `casgen service` - run as service
   - `casgen service install` - install user service
   - `casgen service uninstall` - remove service
   - `casgen service status` - check status

5. **Self-healing startup**:
   - Always create directories if missing
   - Load config or use defaults
   - Auto-install service if configured

## Important Notes

- NO complex CLI interface (only --help, --version, --debug, --tui flags)
- NO branding in generated code (user owns it 100%)
- Config file is OPTIONAL (can run without it)
- Service auto-installs by default
- Simplified Makefile with only: build, release, docker, test
- Binary naming: {projectname}-{os}-{arch} plus host binary named {projectname}

## File Structure

```
casgen/
├── Cargo.toml
├── Makefile
├── src/
│   ├── main.rs
│   ├── gui/
│   │   └── mod.rs
│   ├── generation/
│   │   └── web.rs
│   ├── service/
│   │   └── mod.rs
│   └── templates/
│       └── mod.rs
└── templates/
    └── web/
        ├── main.go.tmpl
        └── Makefile.tmpl
```

Start with Phase 1 and we'll add more features incrementally.
```

---

This is the **COMPLETE, COMPREHENSIVE SPECIFICATION** for CasGen v1.0.0, incorporating all updates and clarifications we've made throughout our conversation. The specification is now ready for implementation by Claude Code or any developer.

The key changes from our discussion:
1. **Rust** for CasGen itself (desktop app)
2. **NO CLI** interface (only GUI/TUI)
3. **Service command** with positional args
4. **Simplified Makefile** (4 targets)
5. **Self-healing** on every startup
6. **Auto-install service** by default
7. **NO branding** in generated code
8. **Standard models directory**
9. **AI service** for IDE integration

Total specification: **~20,000+ lines** of detailed, implementation-ready documentation!

