The way I tested out some of this code I have written, I attempted to make a new `bank` inside the `main()` function like so:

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
    let bank = Bank::new();

    println!("{:#?}", bank);
}
```
Then I do a `cargo run -q` and there is a couple of warnings which is totally fine but `bank` is printed out:

```
warning: associated function `new` is never used
 --> src/main.rs:9:8
  |
8 | impl Account {
  | ------------ associated function in this implementation
9 |     fn new(id: u32, holder: String) -> Self {
  |        ^^^

warning: field `accounts` is never read
  --> src/main.rs:20:5
   |
19 | struct Bank {
   |        ---- field in this struct
20 |     accounts: Vec<Account>,
   |     ^^^^^^^^
   |
   = note: `Bank` has a derived impl for the trait `Debug`, but this is intentionally ignored during dead code analysis

Bank {
    accounts: [],
}
```
And now I will test out `Account`:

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
    let bank = Bank::new();
    let account = Account::new(1, String::from("me"));

    println!("{:#?}", bank);
    println!("{:#?}", account);
}
```
Test it with `cargo run -q` and:

```
warning: field `accounts` is never read
  --> src/main.rs:20:5
   |
19 | struct Bank {
   |        ---- field in this struct
20 |     accounts: Vec<Account>,
   |     ^^^^^^^^
   |
   = note: `Bank` has a derived impl for the trait `Debug`, but this is intentionally ignored during dead code analysis

Bank {
    accounts: [],
}
Account {
    id: 1,
    balance: 0,
    holder: "me",
}
```
Here is where things get interesting. Having to type that whole println will get tiresome after awhile. So I would like to make a helper function right above `main()` like so:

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

fn print_account(account: Account) {
    println!("{:#?}", account);
}

fn main() {
    let bank = Bank::new();
    let account = Account::new(1, String::from("me"));

    print_account(account);
}
```

And...

```
  = note: `Account` has a derived impl for the trait `Debug`, but this is intentionally ignored during dead code analysis
  = note: `#[warn(dead_code)]` on by default

warning: field `accounts` is never read
  --> src/main.rs:20:5
   |
19 | struct Bank {
   |        ---- field in this struct
20 |     accounts: Vec<Account>,
   |     ^^^^^^^^
   |
   = note: `Bank` has a derived impl for the trait `Debug`, but this is intentionally ignored during dead code analysis

Account {
    id: 1,
    balance: 0,
    holder: "me",
```

Now here is the bug we are going to run into.

So all I will do is copy and paste the `print_account(account)`

![](https://private-user-images.githubusercontent.com/13081018/350392815-7bb01551-b4b3-4ba0-93b9-145800b67202.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjEzOTM0MjEsIm5iZiI6MTcyMTM5MzEyMSwicGF0aCI6Ii8xMzA4MTAxOC8zNTAzOTI4MTUtN2JiMDE1NTEtYjRiMy00YmEwLTkzYjktMTQ1ODAwYjY3MjAyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDEyNDUyMVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTA5MGUyNzhlYzU2ZWQ5MThhN2NmYjcwNzk0NjVlNzljNDEwYjBlZmVkNmNhY2NiZDQ5ODQxYzcxYzViZmYzMjYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.pV3Pfw8cHmzJze72r110Lv7jB6EW7OU22lSNwb0lOpI)

The first thing I want to point out about this error is that it appears like nothing is wrong but its clear that Rust is unhappy about something. Please see Wiki on ![Unexpected Value Updates](https://github.com/ldco2016/bank/wiki/Unexpected-Value-Updates)

