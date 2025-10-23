# Project Workflow Template

Drop-in template for seamless Claude Code collaboration across sessions.

## 🎯 What This Is

A file-based workflow system that solves context loss between Claude sessions:
- **Single source of truth**: `context/project-management/PROJECT_STATUS.md`
- **Granular task tracking**: `context/project-management/plans/`
- **Clear handoffs**: Checkboxes + inline notes

## 🚀 Quick Setup

Tell Claude:

```
"Read project-template/README.md and initialize the project workflow system"
```

Claude will:
1. Move `CLAUDE.md` to project root
2. Set up `context/` directory structure
3. Initialize `PROJECT_STATUS.md` with your project info
4. Create first plan template
5. Guide you through customization

## 📦 What's Included

```
project-template/
├── README.md                           # This file
├── CLAUDE.md                           # → Move to project root
└── context/
    ├── design/                         # UI/UX design docs
    │   ├── design-principles.md
    │   └── style-guide.md
    ├── engineering/                    # Tech-specific docs
    │   └── README.md
    └── project-management/             # Workflow system
        ├── PROJECT_STATUS.md           # Current state
        └── plans/
            ├── PLAN_TEMPLATE.md        # Copy for new plans
            ├── active/                 # Current work (1-2 max)
            ├── completed/              # Archived
            └── future/                 # Upcoming

After setup → context/ moves to project root
```

## 🔄 Daily Workflow

**Start every session**:
```
"Read context/project-management/PROJECT_STATUS.md and continue with the active plan"
```

**Claude automatically**:
1. Reads current state
2. Opens active plan
3. Continues from last checkpoint
4. Updates checkboxes as tasks complete

## 🛠️ Manual Setup (Optional)

If you prefer manual setup:

```bash
# 1. Move CLAUDE.md to project root
cp project-template/CLAUDE.md ./

# 2. Move context/ to project root
cp -r project-template/context ./

# 3. Customize files (replace [PLACEHOLDERS])
# - CLAUDE.md: Add project name, tech stack
# - PROJECT_STATUS.md: Set initial phase
# - context/engineering/README.md: Add tech details

# 4. Create first plan
cp context/project-management/plans/PLAN_TEMPLATE.md \
   context/project-management/plans/active/01-setup.md

# 5. Delete project-template/ when done
rm -rf project-template/
```

## 📋 Plan Format

Plans are markdown checklists:

```markdown
# Plan 01: [Name]

## 🎯 Objective
What this achieves in 1-2 sentences

## 📋 Tasks
### Phase 1: [Name]
- [ ] Specific task 1
- [ ] Specific task 2

## 🎯 Success Criteria
- [ ] Feature works
- [ ] Tests pass
```

## 🎯 Key Principles

1. **Plans First** - Check active plan before starting
2. **One Thing at a Time** - Max 1-2 active plans
3. **Document Inline** - Note decisions in plans
4. **Granular Tasks** - Checkable items
5. **Clean Handoffs** - Leave clear status

## 🤖 Automated Initialization

When Claude reads this README, it should:

**Step 1**: Ask these questions
- Project name?
- Tech stack (framework, database, styling)?
- First feature/milestone to work on?

**Step 2**: Execute setup
```bash
# Move CLAUDE.md to root
cp CLAUDE.md ../CLAUDE.md

# Move context/ to root
cp -r context ../context

# Delete this template folder
cd .. && rm -rf project-template/
```

**Step 3**: Customize files
- Update `CLAUDE.md` with project info
- Initialize `PROJECT_STATUS.md` with phase 1
- Move relevant info to `context/engineering/README.md`
- Create `plans/active/01-[first-feature].md`

**Step 4**: Confirm
- Show file structure
- Display next command: `"Read context/project-management/PROJECT_STATUS.md and continue with the active plan"`

---

**That's it!** Tell Claude to read this file and it handles the rest.
