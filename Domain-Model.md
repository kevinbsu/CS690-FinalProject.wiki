### version 1.0

<img width="705" alt="Domain Model" src="https://github.com/user-attachments/assets/e9425e0d-bd94-40e2-9b5d-7c1c33c78daf" />

User:
1. name: string

Purchase:
1. name: string
2. date: datetime
3. total_cost: decimal

Items:
1. name: string
2. date: datetime
3. category: string
4. price: decimal
5. hasWarranty: boolean

Store Policy:
1. name: string
2. date: date
3. description: string

Warranty:
1. name: string
2. expire: date
3. description: string

(Note: Revision after peer review)

Clarification: 
1. The model shows that multiple purchases made by one user.
2. One purchase has multiple items.
3. Store detail is 1 to 1 relationship with purchase not individual item.
4. Not every item has warranty, so item has 1 to 1 relationship with warranty (repair, replacement cost waive etc.)

### version 1.1

<img width="419" alt="revised_domain" src="https://github.com/user-attachments/assets/cca3a2d8-deb4-4bf9-9385-77507222aace" />

### version 1.2

<img width="390" alt="Screenshot 2025-04-24 at 10 08 29 PM" src="https://github.com/user-attachments/assets/7f7b3b6d-63e6-4547-8705-10a013e715c0" />

### version 1.3 (Optional)

<img width="498" alt="Screenshot 2025-04-24 at 10 25 36 PM" src="https://github.com/user-attachments/assets/9da4bd4f-1a93-4f86-8cbe-d2b64c95e285" />
