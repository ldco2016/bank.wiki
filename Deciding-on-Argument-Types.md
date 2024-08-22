With every **function** we write in Rust, we need to think about whether we are **receiving values or refs!**

With every **data structure** we define, we need to think about whether we are **storing values or refs!**

### Bank
Add an account to the list of accounts.
#### Method or Assoc Func?
Method
#### Name
`add_account()`
#### Args
So the question for this one is, is it going to be an account value? `account:Account`, is it going to be a reference to an account? `account: &Account`, or is it going to be a mutable reference to an account: `account: &mut Account`. All three could be potentially viable depending upon what we are trying to achieve inside this function.
![](https://private-user-images.githubusercontent.com/13081018/360572260-f635370f-feec-4834-bdeb-179dc7071266.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjQzNDg1NDYsIm5iZiI6MTcyNDM0ODI0NiwicGF0aCI6Ii8xMzA4MTAxOC8zNjA1NzIyNjAtZjYzNTM3MGYtZmVlYy00ODM0LWJkZWItMTc5ZGM3MDcxMjY2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MjIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODIyVDE3MzcyNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTEzZGQ4Yjg4ZDVkYjNkODVhZTI5NGZmZDZiMmFlN2EwNzcxMzNiZDQwZWE5YTdhZjI0OWQyZjA4OTJiZTNhMTYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.ouLHrmvS64AJQ6ztUJe9BgBVX5jeRyh-x6MlEWbgiH4)

To indicate whether we are taking **ownership**, **read-only** or **mutable ref** depends on the type signature.

Here is the general rule of thumb, but it will not always solve our problems, but will generally lead us down the right path:

### Function Argument Types
- Need to store the argument somewhere? -> **Favor taking ownership (receive a value)**
- Need to do a calculation with the value? -> **Favor receiving a read-only ref**
- Need to change the value in some way? -> **Favor receiving a mutable ref**

We might see cases where we need to store something but we might need a reference or mutable reference, but in this case we are trying to add an account to a list of accounts, so that sounds to me like storage, we are storing some kind of value here. So almost definitely we are falling into the first case, so receive ownership of accounts to store it inside a vector of accounts, so `account: Account`.



