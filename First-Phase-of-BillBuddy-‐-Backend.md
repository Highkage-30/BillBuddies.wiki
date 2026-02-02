===========================
BillBuddies – Backend Context (Pre-Ledger Redesign)
===========================

PROJECT GOAL
------------
BillBuddies is a group expense management backend where:
- Users (Members) belong to Groups
- Expenses are recorded as real-world events
- Money flow is normalized via a logical Central Counter Party (BillBuddy)
- Group settlement and member statements are computed server-side
- Frontend never calculates balances

BillBuddy is a SYSTEM MEMBER (stored in member table).

===========================
CORE DOMAIN ENTITIES
===========================

1) Member
- memberId
- memberName (unique)
- BillBuddy exists as a Member

2) Group
- groupId
- groupName
- description
- createdAt

3) GroupMember
- groupId
- memberId
- joinedAt
- Defines membership + eligibility timing

4) OriginalExpense
- Immutable record of what actually happened
- Fields:
  - originalExpenseId
  - groupId
  - paidByName (must be a group member)
  - paidToName (member | BillBuddy | external)
  - amount
  - expenseDate
  - description
- NOT used directly for balances

5) SplitExpense (Derived)
- Normalizes all cash flow through BillBuddy
- Represents physical money movement
- Generated automatically on expense creation
- Rules:
  - paidBy → BillBuddy
  - BillBuddy → paidTo

6) FundsObligation (Derived)
- Represents who should bear the cost
- Used for value responsibility (not cash)
- Generated automatically on expense creation
- Rules:
  - Member → Member: beneficiary owes full amount
  - Member → External: split equally among eligible members
  - Member → BillBuddy: prefunding (no obligation)

7) Statement (Snapshot)
- Group-wise member summary
- Generated on settlement
- Overwritten every time settlement runs
- Fields:
  - credit
  - debit
  - balance

===========================
API BASE
===========================
/api/v1

===========================
MEMBER APIs
===========================

GET /members
Response:
[
  { "memberId": 3, "memberName": "Arnav" }
]

===========================
GROUP MEMBER APIs
===========================

GET /groups/{groupId}/members
Response:
[
  { "memberId": 3, "memberName": "Arnav", "joinedAt": "2026-01-25T10:00:00" }
]

POST /groups/{groupId}/members
Request:
{ "memberName": "Ishan" }

Response:
{ "groupId": 2, "memberId": 5, "status": "ADDED" }

===========================
EXPENSE APIs
===========================

POST /groups/{groupId}/expenses
Request:
{
  "paidByName": "Arnav",
  "paidToName": "Hotel",
  "amount": 1000,
  "expenseDate": "2026-01-30",
  "description": "Hotel booking"
}

Backend Flow:
1) Validate group exists
2) Validate paidBy member exists
3) Validate paidBy is part of group
4) Save OriginalExpense
5) Generate SplitExpense rows
6) Generate FundsObligation rows

Response:
{
  "originalExpenseId": 22,
  "groupId": 2,
  "status": "CREATED"
}

GET /groups/{groupId}/expenses
Response:
[
  {
    "originalExpenseId": 22,
    "groupId": 2,
    "paidBy": "Arnav",
    "paidTo": "Hotel",
    "amount": 1000,
    "expenseDate": "2026-01-30",
    "description": "Hotel booking"
  }
]

===========================
SETTLEMENT APIs
===========================

POST /groups/{groupId}/settle
Purpose:
- Reads SplitExpense + FundsObligation
- Computes net per member
- Overwrites Statement table

Response:
HTTP 200 OK (no body)

GET /groups/{groupId}/statement
Response:
[
  { "memberName": "Arnav", "credit": 1500, "debit": 1500, "balance": 0 },
  { "memberName": "Kaushik", "credit": 2500, "debit": 2000, "balance": 500 }
]

GET /groups/{groupId}/settle  (Preview)
Purpose:
- Read-only preview
- No DB writes
- Shows who should pay whom

Response:
{
  "groupId": 2,
  "generatedAt": "2026-02-01T16:17:42",
  "settlements": [
    { "fromMemberName": "BillBuddy", "toMemberName": "Kaushik", "amount": 750 }
  ]
}

===========================
MEMBER STATEMENT API
===========================

GET /members/{memberId}/statement
Response:
{
  "memberId": 3,
  "memberName": "Arnav",
  "groups": [
    {
      "groupId": 2,
      "groupName": "Goa Trip",
      "credit": 1500,
      "debit": 1750,
      "balance": -250
    }
  ]
}

===========================
KNOWN PROBLEMS (WHY REDESIGN)
===========================

- SplitExpense + FundsObligation interaction fragile
- Member-to-member logic hard to reason about
- BillBuddy credit/debit semantics confusing
- Debugging required inspecting multiple tables
- Balance correctness easy to break
- Mental model too complex for future extension

===========================
WHAT WAS STABLE
===========================

- API contracts
- UI flow
- Validation rules
- Group/member lifecycle
- Settlement preview concept
- BillBuddy as logical participant

===========================
NEXT STEP (LEDGER REDESIGN)
===========================

- Replace SplitExpense + FundsObligation
- Introduce single ledger table: member_transaction
- Each row = one member, one debit or credit
- Statements and settlements derived purely from ledger
- APIs and UI remain unchanged
