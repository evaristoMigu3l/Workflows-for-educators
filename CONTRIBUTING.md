# 🤝 Contributing

> Thank you for your interest in contributing to **n8n Workflows for Educators**!

---

## How to Contribute

### Adding a New Workflow

1. **Fork** this repository
2. **Create a new folder** with a descriptive name for your workflow
3. **Add your workflow JSON** file (exported from n8n)
4. **Add a README.md** using the [workflow template](./templates/workflow-template.md)
5. **Update the main README** and category index if applicable
6. **Submit a Pull Request** with a clear description

### Workflow Quality Standards

Before submitting, ensure your workflow meets these standards:

| Requirement | Details |
|---|---|
| ✅ **Tested** | Workflow has been tested and works correctly |
| ✅ **Documented** | README includes all required sections (Purpose, Setup, Triggers, Customization) |
| ✅ **No hardcoded credentials** | All sensitive data uses credential nodes, not hardcoded values |
| ✅ **Clear naming** | Nodes have descriptive names (not "Node 1", "Node 2") |
| ✅ **Error handling** | Critical paths have error handling where appropriate |
| ✅ **Education-focused** | Workflow is relevant to educators or academic institutions |

### Folder Structure

```
Your Workflow Name/
├── Your Workflow Name.json    # The n8n workflow file
└── README.md                  # Documentation (use the template)
```

### Naming Conventions

- **Folders:** Use descriptive names with capitalized words (e.g., `Student Attendance Tracker`)
- **JSON files:** Match the workflow name in n8n
- **README:** Always include a `README.md` in each workflow folder

---

## Improving Existing Workflows

- Fix bugs or errors
- Improve documentation
- Add error handling
- Optimize performance
- Update for newer n8n versions

---

## Reporting Issues

If you find a problem with a workflow:

1. Open a **GitHub Issue**
2. Include:
   - Which workflow has the issue
   - Your n8n version
   - Steps to reproduce the problem
   - Error messages (if any)
   - Screenshots (if helpful)

---

## Code of Conduct

- Be respectful and constructive
- Focus on helping educators
- Share knowledge openly
- Credit others' work appropriately

---

> *Every contribution helps educators spend less time on admin and more time teaching!* 🎓
