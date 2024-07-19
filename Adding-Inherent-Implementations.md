![](https://private-user-images.githubusercontent.com/13081018/350186702-b264b4d6-8614-4f30-90be-55d741364c58.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjEzNTI0MjYsIm5iZiI6MTcyMTM1MjEyNiwicGF0aCI6Ii8xMzA4MTAxOC8zNTAxODY3MDItYjI2NGI0ZDYtODYxNC00ZjMwLTkwYmUtNTVkNzQxMzY0YzU4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDAxMjIwNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWY3ZTNlMjNjMjg0YTBkZmQ3Njk1YzUyNmQ2OTQ1Y2ZiYTM3NTE3YzU5MjNlZGM2MzQyNjRmZTY5ZDg4MTg0MWQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.KkJ-6ZtnYaeLNfthZwVAdvE4Vvx2GB05fWGOTHJ_sSQ)

Now that we have defined these two new types inside our program, we are going to start to tie some functionality to them.

![](https://private-user-images.githubusercontent.com/13081018/350188201-a9c49b05-7897-4378-9266-fc4db41fe3db.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjEzNTY3NzUsIm5iZiI6MTcyMTM1NjQ3NSwicGF0aCI6Ii8xMzA4MTAxOC8zNTAxODgyMDEtYTljNDliMDUtNzg5Ny00Mzc4LTkyNjYtZmM0ZGI0MWZlM2RiLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDAyMzQzNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTBiNWRmYjg0YWViYWQ1YWZjMDBmNzIzYmNhNDc0NDk0YTYzOWY3YjI5MzgxNGU3ZjJiMTVkNTA3M2VjODgzNGMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.YJgUyMLD1soiy5RYYywQ2GZpZ23I6X8wxuLwnGHCEkI)

Each row represents a different function that I want to tie to this thing. What should the name and arguments of these methods or associated functions be? And what will they be returning? Having a table like this above is really valuable. 

On our `Bank` struct the first thing we want to make is something to get back an already initialized `Bank` instance. Its very common on a struct we define to make an **associated function** called `new()` and whenever you call this thing we get back a new instance of whatever we are tying this thing to, in this case, a `Bank`.

When making a `new()` `Bank` there really is not any initialization parameters or arguments to pass in because every `Bank` will be initialized with a list of `Accounts`, so nothing to pass in here and we are going to return a `Bank` instance.

```rust
#[derive(Debug)]
struct Account {
    id: u32,
    balance: i32,
    holder: String,
}

#[derive(Debug)]
struct Bank {
    accounts: Vec<Account>
}

impl Bank {
    fn new() -> Self {
        
    }
}

fn main() {
    println!("Hello, world!");
}
```
This is an inherent implementation and that creates and returns an instance of a new bank and because we are referencing `Bank` we can use `Self` instead of `Bank`.

Then we are not going to receive any arguments just make a new `Bank` struct that starts with a completely new list of accounts like so:

```rust
#[derive(Debug)]
struct Account {
    id: u32,
    balance: i32,
    holder: String,
}

#[derive(Debug)]
struct Bank {
    accounts: Vec<Account>,
}

impl Bank {
    fn new() -> Self {
        Bank { accounts: vec![] }
    }
}

fn main() {
    println!("Hello, world!");
}
```
Now we can repeat this process for `Account`.

```rust
#[derive(Debug)]
struct Account {
    id: u32,
    balance: i32,
    holder: String,
}

impl Account {
    fn new() -> Self {
        
    }
}

#[derive(Debug)]
struct Bank {
    accounts: Vec<Account>,
}

impl Bank {
    fn new() -> Self {
        Bank { accounts: vec![] }
    }
}

fn main() {
    println!("Hello, world!");
}
```
Now here we do want to take in some arguments to customize this newly created `Account`, we should probably be required to pass in the **id:** of the account we want to use as an unsigned 32 bit integer like so: **id: u32** and the **holder: String**. We could also start off with a **balance** of zero. We are going to return an already initialized account.

We will go back over and implement this as well.

```rust
#[derive(Debug)]
struct Account {
    id: u32,
    balance: i32,
    holder: String,
}

impl Account {
    fn new(id: u32, holder: String) -> Self {
        Account {
            id,
            holder,
            balance: 0,
        }
    }
}

#[derive(Debug)]
struct Bank {
    accounts: Vec<Account>,
}

impl Bank {
    fn new() -> Self {
        Bank { accounts: vec![] }
    }
}

fn main() {
    println!("Hello, world!");
}
```

