# BillBuddies – Backend Context (Pre-Ledger Redesign)

This page documents the **complete backend context of BillBuddies as it existed before the ledger-first redesign**.  
It is intended to preserve understanding of **what was built, how it worked, and why a redesign was needed**.

---

## 🎯 Project Goal

BillBuddies is a **group expense management backend** where:

- Users (**Members**) belong to **Groups**
- Expenses are recorded as **real-world events**
- Money flow is normalized through a logical **Central Counter Party (BillBuddy)**
- Group settlement and member statements are computed **server-side**
- The frontend **never calculates balances**

> **BillBuddy is a SYSTEM MEMBER**, stored in the `member` table.

---

## 🧩 Core Domain Entities

### 1. Member
- `memberId`
- `memberName` (unique)
- Represents a logical user
- **BillBuddy exists as a Member**

---

### 2. Group
- `groupId`
- `groupName`
- `description`
- `createdAt`
- Represents a shared context (trip, flat, event)

---

### 3. GroupMember
- `groupId`
- `memberId`
- `joinedAt`
- Defines:
  - Group membership
  - Eligibility timing for shared expenses

---

### 4. OriginalExpense
Represents **what actually happened in the real world**.

Fields:
- `originalExpenseId`
- `groupId`
- `paidByName` (must be a group member)
- `paidToName` (member | BillBuddy | external)
- `amount`
- `expenseDate`
- `description`

Characteristics:
- Immutable after creation
- **Never used directly for balances**

---

### 5. SplitExpense (Derived)
Represents **physical money movement**, normalized via BillBuddy.

Rules:
- `paidBy → BillBuddy`
- `BillBuddy → paidTo`

Purpose:
- Normalize all cash flow
- Generated automatically when an expense is created

---

### 6. FundsObligation (Derived)
Represents **value responsibility** (who should bear the cost).

Rules:
- **Member → Member**  
  Beneficiary owes full amount
- **Member → External**  
  Split equally among eligible members
- **Member → BillBuddy**  
  Prefunding → *no obligation*

Purpose:
- Separate *who paid* from *who should pay*

---

### 7. Statement (Snapshot)
Represents a **group-wise settlement snapshot**.

Fields:
- `credit`
- `debit`
- `balance`
- `generatedAt`

Characteristics:
- Generated during settlement
- Overwritten on every settlement
- Fully derived from `split_expense` + `funds_obligation`

---

## 🔗 API Base Path

