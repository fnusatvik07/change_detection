# Employee Sync System - Simple MCP POC

This project demonstrates a simple employee change detection and sync system using **MCP (Model Context Protocol)** and **LangChain**. It automatically detects changes in HR system and syncs them to Payroll system.

---

## 🔍 Purpose

This system automates:

1. **Detect employee changes** using SQLite triggers
2. **Validate changes** for business rules
3. **Generate sync payload** to transfer data
4. **Apply changes** to target system

---

## 📁 Folder Structure

```plaintext
employee-sync-system/
│
├── data/                      # All databases and payloads
│   ├── hr_system.db          # HR database with employees and change_log
│   ├── payroll_system.db     # Payroll database
│   └── sync_payload.json     # Generated payload for transfer
│
├── scripts/                   # Setup and test scripts
│   ├── init_hr_db.py         # Initialize HR database with sample data
│   ├── init_payroll_db.py    # Initialize Payroll database
│   └── test_changes.py       # Make test changes to trigger sync
│
├── hr_mcp_server.py          # MCP server for HR system (3 tools)
├── payroll_mcp_server.py     # MCP server for Payroll system (3 tools)
├── hr_agent.py               # HR agent that detects and sends changes
├── payroll_agent.py          # Payroll agent that receives and applies changes
└── .env                      # Environment variables
```

## 🚀 Quick Start

1. **Initialize databases:**
   ```bash
   python scripts/init_hr_db.py
   python scripts/init_payroll_db.py
   ```

2. **Start MCP servers:**
   ```bash
   python hr_mcp_server.py      # Port 7001
   python payroll_mcp_server.py # Port 7002
   ```

3. **Test the sync:**
   ```bash
   python scripts/test_changes.py  # Make changes to HR
   python hr_agent.py             # Detect and send changes
   python payroll_agent.py        # Receive and apply changes
   ```

## 🔧 Tools

**HR System (hr_mcp_server.py):**
- `detect_changes` - Find unprocessed employee changes
- `validate_changes` - Check business rules
- `generate_payload` - Create sync payload

**Payroll System (payroll_mcp_server.py):**
- `receive_payload` - Accept incoming changes
- `validate_sync_data` - Validate for payroll system
- `apply_changes` - Update payroll database

## 🧪 Real-world Use Case

**Scenario:** HR updates employee salary → Automatically syncs to Payroll for next pay period

1. HR updates John Doe's salary from $95,000 to $98,000
2. Database trigger logs the change
3. HR agent detects change and validates it
4. HR agent generates payload and sends to Payroll
5. Payroll agent receives, validates, and applies the change
6. John's next paycheck reflects the new salary
