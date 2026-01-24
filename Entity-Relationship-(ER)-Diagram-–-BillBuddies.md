# 📐 Entity Relationship (ER) Diagram – BillBuddies

This page documents the **database design** for the BillBuddies system.  
The ER model is designed to support **expense tracking, novation, netting**, and **central counter party (CCP)** based settlement.

The schema ensures:
- Data consistency
- Minimal redundancy
- Clear separation between real-world payments and settlement logic

---

## 🧠 Design Philosophy

BillBuddies is **not** a simple peer-to-peer expense tracker.

Key design principles:
- Real payments are recorded separately from settlement obligations
- All member-to-member obligations are **novated** to a Central Counter Party (**BillBuddy**)
- **Netting** is applied to compute final balances
- Statements are always derived data and can be regenerated

---

## 🏛️ Core Entities Overview

### 1️⃣ Member
Represents a user in the system.  
Includes a **mandatory fixed member called `BillBuddy`**, which acts as the **Central Counter Party (CCP)**.

- Every expense and settlement eventually routes through BillBuddy
- Prevents circular debts between members

---

### 2️⃣ Group
Represents an expense group (trip, project, hostel, etc.).

- Members can belong to multiple groups
- Expenses are always scoped to a group

---

### 3️⃣ Group Member
A junction table defining **many-to-many** relationship between members and groups.

- Tracks when a member joined a group
- Enforces group membership before expenses can be recorded

---

### 4️⃣ Original Expense
Represents **real-world money flow**.

Examples:
- Arnav paid ₹1000 to Hotel
- Rohit paid ₹500 to BillBuddy

Key points:
- Captures **who actually paid whom**
- Does NOT perform netting or settlement
- Acts as the source of truth

---

### 5️⃣ Split Expense (After Novation)
Represents obligations **after novation**.

- All debts are converted into:
  - `Member → BillBuddy` or
  - `BillBuddy → Member`
- No direct member-to-member settlements exist here

This table enables:
- Netting
- Settlement optimization
- Clean ledger structure

---

### 6️⃣ Statement
Represents the **net position** of a member within a group.

- Debit: Amount member owes
- Credit: Amount member should receive
- Balance: Net payable / receivable

⚠️ This table is **overwritten on every settlement**  
It is derived from `split_expense`, not manually edited.

---

## 🔗 Relationship Summary

- A **member** can belong to many groups
- A **group** has many members
- A **group** has many expenses
- An **original expense** can generate multiple split expenses
- A **statement** exists per member per group

---

## 🧾 ER Diagram Schema (DBML)

```dbml
Table member {
  member_id int [pk, increment]
  member_name varchar [not null, unique, note: "BillBuddy is fixed CCP and must exist"]

  Indexes {
    (member_name) [unique]
  }
}

Table group {
  group_id int [pk, increment]
  group_name varchar [not null]
  description text
  created_at timestamp

  Indexes {
    (group_name)
  }
}

Table group_member {
  group_id int [not null]
  member_id int [not null]
  joined_at timestamp

  Indexes {
    (group_id, member_id) [pk]
    (member_id)
  }
}

Table original_expense {
  original_expense_id int [pk, increment]
  group_id int [not null]
  paid_by int [not null, note: "Must be member of group"]
  paid_to int [not null, note: "Can be member or BillBuddy"]
  amount decimal [not null]
  expense_date date
  description text

  Indexes {
    (group_id)
    (paid_by)
    (paid_to)
    (group_id, expense_date)
  }

  Note: "Represents real-world money flow"
}

Table split_expense {
  split_expense_id int [pk, increment]
  group_id int [not null]
  from_member int [not null]
  to_member int [not null]
  amount decimal [not null]
  original_expense_id int [not null]
  created_at timestamp

  Indexes {
    (group_id)
    (from_member)
    (to_member)
    (original_expense_id)
  }

  Note: "Generated via novation using BillBuddy"
}

Table statement {
  group_id int [not null]
  member_id int [not null]
  debit decimal
  credit decimal
  balance decimal
  settlement_date timestamp

  Indexes {
    (group_id, member_id) [pk]
  }

  Note: "Overwritten on every settlement"
}

Ref: group_member.group_id > group.group_id
Ref: group_member.member_id > member.member_id

Ref: original_expense.group_id > group.group_id
Ref: original_expense.paid_by > member.member_id
Ref: original_expense.paid_to > member.member_id

Ref: split_expense.group_id > group.group_id
Ref: split_expense.from_member > member.member_id
Ref: split_expense.to_member > member.member_id
Ref: split_expense.original_expense_id > original_expense.original_expense_id

Ref: statement.group_id > group.group_id
Ref: statement.member_id > member.member_id
