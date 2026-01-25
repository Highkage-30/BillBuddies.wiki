# GET Members of a Group

### **GET** `/api/v1/groups/{groupId}/members`

Fetch all members mapped to a specific group.

---

## 📌 Usage

- Group page → Members tab
- Displays member list in center content

---

## 🔗 Path Parameters

| Name | Type | Required | Description |
|----|----|----|----|
| groupId | Long | ✅ | Unique identifier of the group |

---

## ✅ Success Response

### **200 OK**

Returned when the group exists.  
If the group has no members, an empty list is returned.

```json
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
