![](https://private-user-images.githubusercontent.com/13081018/350186702-b264b4d6-8614-4f30-90be-55d741364c58.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjEzNTI0MjYsIm5iZiI6MTcyMTM1MjEyNiwicGF0aCI6Ii8xMzA4MTAxOC8zNTAxODY3MDItYjI2NGI0ZDYtODYxNC00ZjMwLTkwYmUtNTVkNzQxMzY0YzU4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDAxMjIwNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWY3ZTNlMjNjMjg0YTBkZmQ3Njk1YzUyNmQ2OTQ1Y2ZiYTM3NTE3YzU5MjNlZGM2MzQyNjRmZTY5ZDg4MTg0MWQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.KkJ-6ZtnYaeLNfthZwVAdvE4Vvx2GB05fWGOTHJ_sSQ)

Time to start writing some code. We need something to represent a bank and we need to make something to represent an account. A bank is going to have multiple accounts tied to it from zero to 10, 20 or 30 and beyond. Tied to **bank** and **account** we want to have some set functionality.

![](https://private-user-images.githubusercontent.com/13081018/350188201-a9c49b05-7897-4378-9266-fc4db41fe3db.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjEzNTY3NzUsIm5iZiI6MTcyMTM1NjQ3NSwicGF0aCI6Ii8xMzA4MTAxOC8zNTAxODgyMDEtYTljNDliMDUtNzg5Ny00Mzc4LTkyNjYtZmM0ZGI0MWZlM2RiLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDAyMzQzNVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTBiNWRmYjg0YWViYWQ1YWZjMDBmNzIzYmNhNDc0NDk0YTYzOWY3YjI5MzgxNGU3ZjJiMTVkNTA3M2VjODgzNGMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.YJgUyMLD1soiy5RYYywQ2GZpZ23I6X8wxuLwnGHCEkI)

So the **bank** and **account** objects should have some different methods and associated functions tied to them and the **bank** should be represented using some type of struct and same thing for **account**, so two different structs like so:

```rust
struct Account {}

fn main() {
    println!("Hello, world!");
}
```
Inside of our `Account` struct we are going to have a couple of different fields, we are going to have a **balance**, that will be a positive **integer**. We will store this as a signed integer where **1023** will represent **$10.23**. The **id** will be an **Unsigned Integer** because it doesnt really make sense to have a negative id. Finally, a **holder** will be the name of the person who holds this account. So we will add in these fields to our `Account` struct definition.

```rust
struct Account {
    id: u32,
    balance: i32,
    holder: String,
}

fn main() {
    println!("Hello, world!");
}
```
At some point in time we are probably going to want to print out an `Account` so we can debug it. To do that we add on that attribute of derive debug like so:

```rust
#[derive(Debug)]
struct Account {
    id: u32,
    balance: i32,
    holder: String,
}

fn main() {
    println!("Hello, world!");
}
```

We now make a **bank** struct and have some kind of list of accounts like so:

```rust
#[derive(Debug)]
struct Account {
    id: u32,
    balance: i32,
    holder: String,
}

struct Bank {
    accounts:
}

fn main() {
    println!("Hello, world!");
}
```
And we probably want this to be a list that can grow and shrink in size and a really good type to use for that would be a vector because vectors can grow and shrink in size:

```rust
#[derive(Debug)]
struct Account {
    id: u32,
    balance: i32,
    holder: String,
}

struct Bank {
    accounts: Vec<>
}

fn main() {
    println!("Hello, world!");
}
```
Whenever we define a vector type we place the angle brackets and contain a list of `Account` structs like so:

```rust
#[derive(Debug)]
struct Account {
    id: u32,
    balance: i32,
    holder: String,
}

struct Bank {
    accounts: Vec<Account>
}

fn main() {
    println!("Hello, world!");
}
```

We are also going to want to print out a bank at some point in time for debugging purposes so will have to list out derive debug at the top once again like so:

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

fn main() {
    println!("Hello, world!");
}
```





