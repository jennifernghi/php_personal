# PHP Personal Starter

A minimal PHP web starter project with a clean home page and a lightweight local workflow.

## 1) Prerequisites

Install these tools on your machine:

- **PHP 8.1+** (CLI)
- **Git**
- **Visual Studio Code**

Optional but recommended:
- **Composer** (for dependency management)

### Verify installation

Run in a terminal:

```bash
php -v
git --version
code --version
```

---

## 2) Clone the project

```bash
git clone <your-repo-url>
cd php_personal
```

---

## 3) Open in VS Code

From the project folder:

```bash
code .
```

### Recommended VS Code extensions

Install these from the Extensions marketplace:

1. **PHP Intelephense** (bmewburn.vscode-intelephense-client)
2. **PHP Debug** (xdebug.php-debug)
3. **EditorConfig for VS Code** (EditorConfig.EditorConfig) *(optional)*

---

## 4) Run locally (built-in PHP server)

From the root of this repository:

```bash
php -S localhost:8000
```

Then open:

- `http://localhost:8000`

Stop the server with:

- `Ctrl + C`

---

## 5) Run and debug in VS Code

### Option A: Simple run in VS Code terminal

1. Open **Terminal** in VS Code.
2. Run:
   ```bash
   php -S localhost:8000
   ```
3. Open browser at `http://localhost:8000`.

### Option B: Debug setup with Xdebug (optional)

1. Install and enable **Xdebug** in your local PHP installation.
2. Add or update your `php.ini` with:

   ```ini
   xdebug.mode=debug
   xdebug.start_with_request=yes
   xdebug.client_host=127.0.0.1
   xdebug.client_port=9003
   ```

3. In VS Code, open **Run and Debug** and create a PHP launch configuration (requires PHP Debug extension).
4. Start debugging and place breakpoints in `index.php`.

---

## 6) Project structure

```text
php_personal/
├─ index.php
├─ styles.css
└─ README.md
```

---

## 7) Quick development tips

- Keep PHP templates simple and readable.
- Separate visual styles into `styles.css`.
- Use semantic HTML for accessibility and maintainability.
- If you later add packages, initialize Composer:

```bash
composer init
```

---

## 8) Troubleshooting

- **`php: command not found`**
  - PHP is not installed or not added to your PATH.
- **Port 8000 already in use**
  - Run on another port:
    ```bash
    php -S localhost:8080
    ```
- **VS Code can’t debug**
  - Verify Xdebug is enabled and port `9003` matches your launch configuration.

