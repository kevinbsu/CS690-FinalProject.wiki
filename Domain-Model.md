<img width="705" alt="Domain Model" src="https://github.com/user-attachments/assets/e9425e0d-bd94-40e2-9b5d-7c1c33c78daf" />

User:
1. name: string

Purchase:
1. name: string
2. date: date
3. price: double

Item:
1. name: string
2. date: date
3. category: string

Store Policy:
1. name: string
2. date: date
3. description: string

Warranty:
name: string
expire: date

(Note: Revision after peer review)

Clarification: 
1. The model shows that multiple purchases made by one user.
2. One purchase has multiple items.
3. Store detail is 1 to 1 relationship with purchase not individual item.
4. Not every item has warranty, so item has 1 to 1 relationship with warranty (repair, replacement cost waive etc.)

<img width="423" alt="revised_domain" src="https://github.com/user-attachments/assets/8ca2767e-1e4e-4638-b942-fe619b7a36f1" />

