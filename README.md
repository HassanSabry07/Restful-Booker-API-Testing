# 🚀 Restful Booker API Testing Project

## 📌 Overview
Full API testing project for Restful Booker covering 
Auth, Booking CRUD, and Health Check.

## 🛠️ Tools Used
- Postman
- Collection Runner
- Environment Variables

## 📋 Test Cases
- 16 Test Cases (Happy Path + Negative + Edge Cases)
- 12 Passed ✅ | 4 Failed ❌

## 🐛 Bugs Found
| ID | Summary | Severity |
|---|---|---|
| BUG-01 | PUT works without token | Critical |
| BUG-02 | Missing field returns 500 | Major |
| BUG-03 | Invalid dates accepted | Major |
| BUG-04 | PATCH works without token | Major |
| BUG-05 | Double DELETE returns 405 | Minor |

## ▶️ How to Run
1. Import Collection JSON into Postman
2. Import Environment JSON
3. Run Collection Runner
