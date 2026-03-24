# AI Augmented Engineering
## Principle of Professional Prompts
 **Correct Structure of Prompts** 
 - Role + Context + Task + Output + Constraint
 - **Example** : 
```text
Bạn là chuyên gia SQL Server.

Tôi có bảng person gồm: id, username, email, role.

Hãy viết câu lệnh SQL để:
- Lấy tất cả user có role = 'admin'
- Sắp xếp theo id giảm dần

Trả lời chỉ gồm câu SQL, không giải thích.
```
 **Chain of thoughts**
 - Force AI to think step by step to understand better about problems
 - **Example** : 
```text
Tôi cần dùng PySpark tìm user online lâu nhất mỗi ngày từ file logs. Hãy suy nghĩ từng bước:
Bước 1: Làm sao để parse timestamp?
Bước 2: Logic gom nhóm (groupby) theo ngày và user thế nào?
Bước 3: Dùng Window function gì để tìm ra người có thời gian cao nhất?
Sau khi phân tích logic xong, hãy viết code.
```

 **Few-shot Prompting**
 - Give AI some examples to do calculate or predict the same answer
 - **Example** :
```text
Hãy trích xuất tên đường và quận từ chuỗi sau, trả về định dạng JSON. Dưới đây là các ví dụ mẫu:

Input: "số 15 đ. Lê lợi, q.1, hcm"
Output: {"street": "Lê Lợi", "district": "Quận 1"}

Input: "234 nguyễn trãi, q thanh xuân hn"
Output: {"street": "Nguyễn Trãi", "district": "Quận Thanh Xuân"}

Input: "hẻm 50 trần phú, q5"
Output: [AI tự điền kết quả dựa theo quy luật]
```