# Developer Setup

Compact setup for consistent commits and formatting.

## Contents

- **Code Style** (IDE + auto-format)
- **Git Hooks** (prepare-commit-msg)

## Code Style

**Quick setup for new developers** - Ready in 3 minutes!

### Quick Start

#### 1. Enable Code Style

1. Open IntelliJ IDEA and load the project
2. **Settings** → **Editor** → **Code Style**
3. Select **"Project"** from the Scheme dropdown
   - Automatically loaded from `.idea/codeStyles/Project.xml`
     - if not import it via the the little gear icon first
4. Enable **"Use per-project settings"** (if available)
5. ✅ Enable **"Enable EditorConfig support"**
6. Click **Apply** → **OK**

> 💡 If "Project" doesn't appear: Restart IntelliJ IDEA

#### 2. Enable Auto-Format (Required)

1. **Settings** → **Tools** → **Actions on Save**
2. ✅ Enable **"Reformat code"**
3. ✅ Enable **"Optimize imports"**
4. Click **Apply** → **OK**

**Done!** 🎉 Code will now auto-format on save.

---

### Code Style Overview

Follows **[Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)**:

- ✅ **Egyptian Braces**: `{` on same line
- ✅ **Import Order**: java → javax → org → com → static
- ✅ **Spaces**: `if (condition)` not `if(condition)`
- ✅ **Indentation**: 4 spaces
- ✅ **Line Length**: Max 120 characters

---

### Test

Create a test file and format with `Ctrl+Alt+L` (Windows/Linux) or `Cmd+Option+L` (macOS):

**Before:**

```java
public void test()
{
    if(condition)
    {
        System.out.println("test");
    }
}
```

**After (correct):**

```java
public void test() {
    if (condition) {
        System.out.println("test");
    }
}
```

---

### Troubleshooting

**Code style not applied?**

- Restart IntelliJ IDEA
- Verify **"Project"** scheme is selected

**Auto-format not working?**

- Check **Settings** → **Tools** → **Actions on Save**
- Both options must be enabled

**Imports not sorted?**

- Use **Code** → **Optimize Imports** (`Ctrl+Alt+O` / `Cmd+Option+O`)

---

### Code Style Examples

#### Egyptian Braces (Google Style Guide)

**✅ Correct:**

```java
public void method() {
    if (condition) {
        // code
    } else {
        // code
    }
}
```

**❌ Incorrect:**

```java
public void method()
{
    if (condition)
    {
        // code
    }
    else
    {
        // code
    }
}
```

#### Spaces (Google Style Guide)

**✅ Correct:**

```java
if (condition) {          // Space between if and (
    int result = a + b;    // Spaces around operators
    String x = a != null ? a : "default";
    Runnable r = () -> {};
}
```

**❌ Incorrect:**

```java
if(condition) {
    int result = a+b;
    String x = a!=null?a:"default";
    Runnable r = ()->{};
}
```

---

### Need Help?

- **Issues?** → Restart IntelliJ IDEA
- **Details?** → [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)

## Git Hooks

Short guide for the `prepare-commit-msg` hook that enforces signed-off commits and derives co-authors from `@username` mentions.

#### Why

- Automatically appends `Signed-off-by` for the committer.
- Converts `@username` in the commit message into `Co-Authored-By` trailers based on `.coauthors`.
- Prevents manual `Co-Authored-By` lines to avoid mistakes.

#### Install

```bash
cp scripts/git-hooks/prepare-commit-msg .git/hooks/prepare-commit-msg
chmod +x .git/hooks/prepare-commit-msg
```

or use
`./scripts/setup-hooks.bat` / `./scripts/setup-hooks.sh`

Prereqs: `git config user.name` and `git config user.email` set. Co-author mapping lives in `.coauthors` (format: `github-username=Full Name <email>`).

#### Use

- Write commits normally, add collaborators as `@username` in the commit message.
- The hook strips the `@mentions`, adds matching `Co-Authored-By` lines, then adds your `Signed-off-by`.
- If an `@username` is not in `.coauthors`, you get a warning; merges/squashes are skipped.
- Do not type `Co-Authored-By` manually—the hook will block the commit.

#### Quick Test

```bash
git commit -m "feat: improve metrics reporter @someuser"
git log -1 --format=%B   # should show Co-Authored-By + Signed-off-by trailers
```


