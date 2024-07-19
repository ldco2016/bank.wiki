![](https://private-user-images.githubusercontent.com/13081018/350186702-b264b4d6-8614-4f30-90be-55d741364c58.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjEzNTI0MjYsIm5iZiI6MTcyMTM1MjEyNiwicGF0aCI6Ii8xMzA4MTAxOC8zNTAxODY3MDItYjI2NGI0ZDYtODYxNC00ZjMwLTkwYmUtNTVkNzQxMzY0YzU4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDAxMjIwNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWY3ZTNlMjNjMjg0YTBkZmQ3Njk1YzUyNmQ2OTQ1Y2ZiYTM3NTE3YzU5MjNlZGM2MzQyNjRmZTY5ZDg4MTg0MWQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.KkJ-6ZtnYaeLNfthZwVAdvE4Vvx2GB05fWGOTHJ_sSQ)

So this code represents a bank thats going to hold on to many different accounts owned by a separate person and each account will have some data in it, so we will have a **balance**, **acount_number** and **holder**. We can have as many accounts as we want and thats it.

The real goal is to verify that I know about the different systems in Rust.

We will make a struct to represent the bank and another to represent the account.

You can see that in the tables below:

![](https://private-user-images.githubusercontent.com/13081018/350188201-a9c49b05-7897-4378-9266-fc4db41fe3db.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjEzNTY3NzUsIm5iZiI6MTcyMTM1NjQ3NSwicGF0aCI6Ii8xMzA4MTAxOC8zNTAxODgyMDEtYTljNDliMDUtNzg5Ny00Mzc4LTkyNjYtZmM0ZGI0MWZlM2RiLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDAyMzQzNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTBiNWRmYjg0YWViYWQ1YWZjMDBmNzIzYmNhNDc0NDk0YTYzOWY3YjI5MzgxNGU3ZjJiMTVkNTA3M2VjODgzNGMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.YJgUyMLD1soiy5RYYywQ2GZpZ23I6X8wxuLwnGHCEkI)

The first table at the top describes some different functions and methods we want to tie to our bank struct. So for the different functions I put a description of what I want to do. We are going to decide whether each of these is going to be a method or an associated function. We wil have to decide on a **name**, **Args** if any, and what it **returns**. Same thing for account as well.

Thats the general idea of this project.