# CLAUDE.md

Instructions for Claude Code when working in this repository.

## 🚀 Start Here

**Every session begins**:
```
"Read context/project-management/PROJECT_STATUS.md and continue with the active plan"
```

This tells you:
- Current phase and focus
- Active plan to work on
- What was just completed

---

## Project Overview

**[PROJECT_NAME]** - [One sentence description]

**Tech Stack:**
- [Framework] (e.g., Next.js 15, React 19)
- [Database] (e.g., Supabase PostgreSQL)
- [Styling] (e.g., Tailwind CSS v4)
- [Other tools]

**Path Aliases**: `@/*` → `./src/*` (update as needed)

---

## 📋 Workflow System

This project uses **plan-based workflow** for managing work across sessions.

### Core Concept

- **Source of truth**: `context/project-management/PROJECT_STATUS.md`
- **Task tracking**: `context/project-management/plans/`
- **Handoff mechanism**: Checkboxes + inline notes

### Session Flow

**1. Start Session**
```
Read PROJECT_STATUS.md → Check active plan → Continue from checkpoint
```

**2. During Work**
- Follow active plan checklist
- Update `[ ]` → `[x]` as you complete tasks
- Add inline notes for decisions/blockers
- Keep PROJECT_STATUS.md current

**3. End Session**
- Update PROJECT_STATUS.md if needed
- Note blockers or important decisions
- Move completed plans to `completed/`

### Plan Structure

```markdown
# Plan ##: [Name]

## 🎯 Objective
[What this achieves]

## 📋 Tasks
### Phase 1: [Name]
- [ ] Task 1
- [ ] Task 2

## 🎯 Success Criteria
- [ ] [Definition of done]
```

**Naming**: `##-descriptive-name.md` (e.g., `02-auth-setup.md`)

---

## 🗂️ Project Structure

```
[project-name]/
├── context/
│   ├── project-management/
│   │   ├── PROJECT_STATUS.md      # 👈 Start here
│   │   └── plans/
│   │       ├── active/            # Current work (1-2 max)
│   │       ├── completed/         # Done
│   │       └── future/            # Upcoming
│   ├── engineering/
│   │   └── README.md              # Tech details
│   └── design/                    # UI/UX docs (if applicable)
│       ├── design-principles.md
│       └── style-guide.md
│
├── src/                           # Application code
└── [other directories]
```

---

## 💻 Development

```bash
[start-command]      # Start dev server
[build-command]      # Production build
[test-command]       # Run tests
[lint-command]       # Run linter
```

**Port Usage**: [Any notes about ports, processes, etc.]

---

## 📝 Key Guidelines

### Engineering Details
See `context/engineering/README.md` for:
- Architecture details
- Database schema
- API patterns
- Code conventions
- Setup instructions

### Design System (if applicable)
See `context/design/` for:
- Design principles
- Style guide
- Component patterns

**Visual QA**: After UI changes, use MCP Playwright tools:
1. Navigate to pages: `mcp__playwright__browser_navigate`
2. Verify design compliance
3. Screenshot: `mcp__playwright__browser_take_screenshot` at 1440px
4. Check console: `mcp__playwright__browser_console_messages`

---

## 🎯 Workflow Principles

1. **Plans First** - Check active plan before starting
2. **One Thing at a Time** - Max 1-2 active plans
3. **Document Decisions** - Note choices inline
4. **Test Early** - Verify before moving on
5. **Granular Tasks** - Break into checkable items
6. **Clear Handoffs** - Leave breadcrumbs

---

## 📚 Documentation

**Project Management:**
- `context/project-management/PROJECT_STATUS.md` - Current state
- `context/project-management/plans/active/` - Active work

**Engineering:**
- `context/engineering/README.md` - Tech details

**Design (if applicable):**
- `context/design/design-principles.md`
- `context/design/style-guide.md`

---

**Last Updated**: [DATE]
