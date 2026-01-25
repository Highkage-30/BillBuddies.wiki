# 👤 Member APIs – BillBuddies

This page documents ALL Member-related APIs in the BillBuddies project.

Scope:
- Group-scoped member management (map / unmap members)
- Global member read-only views
- Used by:
  - Group → Members tab
  - Navbar → Members page
- No Group, Expense, Settlement, or Summary APIs are covered here

------------------------------------------------------------
COMPLETE MEMBER API LIST
------------------------------------------------------------

1. GET     /api/v1/groups/{groupId}/members
2. POST    /api/v1/groups/{groupId}/members
3. DELETE  /api/v1/groups/{groupId}/members/{memberId}
4. GET     /api/v1/members
5. GET     /api/v1/members/{memberId}

============================================================
GET APIs
============================================================

------------------------------------------------------------
1. Get Members of a Group
------------------------------------------------------------

GET /api/v1/groups/{groupId}/members

Description:
Fetch all members mapped to a specific group.

Used By:
- Group page → Members tab

Path Parameters:
- groupId (Long, required)

Success Response: 200 OK

[
  {
    "memberId": 1,
    "memberName": "Arnav"
  },
  {
    "memberId": 2,
    "memberName": "BillBuddy"
  }
]

Error Response: 404 NOT FOUND

{
  "status": 404,
  "message": "Group not found for id: 10"
}

------------------------------------------------------------
2. Get All Members (Global)
------------------------------------------------------------

GET /api/v1/members

Description:
Fetch all members in the system.

Used By:
- Navbar → Members page

Query Parameters (optional):
- search : string

Success Response: 200 OK

[
  {
    "memberId": 1,
    "memberName": "Arnav"
  },
  {
    "memberId": 2,
    "memberName": "Rohit"
  }
]

------------------------------------------------------------
3. Get Member Detail with Group-wise Net Statement
------------------------------------------------------------

GET /api/v1/members/{memberId}

Description:
Fetch member details along with group-wise debit, credit, and net balance.

Used By:
- Clicking a member name anywhere in the UI

Path Parameters:
- memberId (Long, required)

Success Response: 200 OK

{
  "memberId": 1,
  "memberName": "Arnav",
  "groups": [
    {
      "groupId": 10,
      "groupName": "Trip Goa",
      "debit": 0,
      "credit": 1200,
      "net": 1200
    },
    {
      "groupId": 12,
      "groupName": "Flat Rent",
      "debit": 500,
      "credit": 0,
      "net": -500
    }
  ]
}

Error Response: 404 NOT FOUND

{
  "status": 404,
  "message": "Member not found"
}

============================================================
POST APIs
============================================================

------------------------------------------------------------
4. Add Member to Group (Create or Map)
------------------------------------------------------------

POST /api/v1/groups/{groupId}/members

Description:
Adds a member to a group.
- Creates member if not exists
- Maps existing member to group
- Prevents duplicate mapping

Used By:
- Group page → Members tab → Add Member

Path Parameters:
- groupId (Long, required)

Request Body:

{
  "memberName": "Rohit"
}

Success Response: 201 CREATED

{
  "memberId": 5,
  "memberName": "Rohit",
  "status": "CREATED_AND_MAPPED"
}

Success Response: 200 OK

{
  "memberId": 3,
  "memberName": "Arnav",
  "status": "EXISTING_AND_MAPPED"
}

Error Response: 409 CONFLICT

{
  "status": 409,
  "message": "Member already exists in group"
}

Error Response: 404 NOT FOUND

{
  "status": 404,
  "message": "Group not found"
}

============================================================
DELETE APIs
============================================================

------------------------------------------------------------
5. Remove Member from Group (Unmap)
------------------------------------------------------------

DELETE /api/v1/groups/{groupId}/members/{memberId}

Description:
Unmaps a member from a group.
Does NOT delete the member globally.

Used By:
- Group page → Members tab → Remove Member

Path Parameters:
- groupId (Long, required)
- memberId (Long, required)

Success Response: 204 NO CONTENT
(No response body)

Error Response: 400 BAD REQUEST

{
  "status": 400,
  "message": "Member not part of group"
}

Error Response: 404 NOT FOUND

{
  "status": 404,
  "message": "Group or member not found"
}

============================================================
DESIGN DECISIONS
============================================================

- Members are created only via group context
- No global Add Member API
- Global Member APIs are read-only
- Member removal only unmaps from group
- Left sidebar is static; APIs serve center content only

============================================================
NEXT STEPS
============================================================

- Implement POST Add Member API
- Implement DELETE Member API
- Add Swagger / OpenAPI annotations
- Move to Expense APIs
