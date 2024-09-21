The next functions we are going to work on are going to be tied to our **Account**. So tied to our **Account**, I want to have two functions that are going to be very similar in nature. One is going to add in some amount of money to the accounts 'balance'. The other is going to remove some amount of money, both of these will be methods because we have to operate on an instance of **Account**. For adding money to an account the method is `deposit()` and taking money out is `withdraw()`. 

#### Accounts
Our balance is `balance: i32` which is a 32 bit integer and it cannot have a decimal point on it. What works nicely is an argument of `amount: i32`. We have to ask ourselves, is this going to be a value or a reference `&` or a mutable reference `&mut`? Let's consider this in diagram format.
![](https://private-user-images.githubusercontent.com/13081018/369577960-9a7cd378-d9e8-4dda-afdf-4d1ffb61ac2b.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjY4NzcyMTgsIm5iZiI6MTcyNjg3NjkxOCwicGF0aCI6Ii8xMzA4MTAxOC8zNjk1Nzc5NjAtOWE3Y2QzNzgtZDllOC00ZGRhLWFmZGYtNGQxZmZiNjFhYzJiLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA5MjElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwOTIxVDAwMDE1OFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWUzYmJiNTY5MTA0ZWIwMTdkNWE1N2UyNDJjYTllMTY5NDhjNDJmNTEwYzljY2E2ZjIyMWMwNWEzZTczNjY2YzImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.uOuaVMl6aaaZEzHFMZ8ARzYMRAvxovidBxv6g6kk-_Q)
So in the above diagrams I am just showing the deposit function, not the `withdraw()`. We have three different options available to us we can receive that `amount` argument as a value, `i32`, we can receive it as a read-only reference like so: `&i32` or a mutable reference: `&mut i32`. In this case we are not trying to modify the `amount`, we are changing the **Account** balance, but we are not trying to change `amount` itself.

So in this case I don't think we need to receive the `amount` as a mutable ref `&mut i32`. So we can throw that option out right away. So should we receive this as a value, `i32` or a reference, `& i32`.
![](https://private-user-images.githubusercontent.com/13081018/369579293-01d98afb-2160-475b-9bff-60c1d1c2ecd1.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjY4Nzc2MjksIm5iZiI6MTcyNjg3NzMyOSwicGF0aCI6Ii8xMzA4MTAxOC8zNjk1NzkyOTMtMDFkOThhZmItMjE2MC00NzViLTliZmYtNjBjMWQxYzJlY2QxLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA5MjElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwOTIxVDAwMDg0OVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTg5NmZhYzc2Y2I2OGZmZjYyZjkxY2IxYjg4MWQ0YzkyNjA3NDBhNGRlMGUzNzYwMTE5ODZkMjEzZWIwMWExYjImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.BdZwrbCtY6DadivQakn9Jd3dXl1azDAnj3W2ip4L4YA)
If we need to do a calculation on a value we might favor receiving that as a **read-only** reference. We are trying to take in this amount so we can do some calculation with it, but, here is corner case. 

I want you to recall, rule number 7 which says some kinds of values are going to be copied than moved, so it doesn't really matter if `i32` is a value or a reference `&i32` because either way, we can continue to make use of deposit amount as much as we want. We can add in a `println!()` amount that will not cause an error because we make a copy of it like so:

```rust
impl Account {
  fn deposit(&mut self, amount: i32) {}
}
fn main() {
  let mut account = /* */;
  let deposit_amount = 500;

  account.deposit(deposit_amount);
  println!("{}", deposit_amount);

  account.deposit(&deposit_amount);
}
```
So the above receives the amount as a value and we would get no errors.


```rust
impl Account {
  fn deposit(&mut self, amount: &i32) {}
}
fn main() {
  let mut account = /* */;
  let deposit_amount = 500;

  account.deposit(deposit_amount);
  println!("{}", deposit_amount);

  account.deposit(&deposit_amount);
}
```
Above we are receiving the amount as a read-only ref and we would still get no error.

So for right now `amount: i32` will be received as a value and to be more specific, a copied value because it is a number. For our return value we can return the updated balance that will be an `i32`. Lets implement this in our editor.

```rust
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

    fn deposit(&mut self, amount: i32) {

    }
}
```
Because we are making a change to the struct so we need to receive a mutable reference to self.

And we are trying to add in an additional amount to `balance` like so:
```rust
 fn deposit(&mut self, amount: i32) -> i32 {
        self.balance += amount;

    }
```
And then we need to return the balance like so:
```rust
fn deposit(&mut self, amount: i32) -> i32 {
        self.balance += amount;
        self.balance
    }
```
I will repeat that for withdraw like so:
```rust
 fn deposit(&mut self, amount: i32) -> i32 {
        self.balance += amount;
        self.balance
    }

    fn withdraw(&mut self, amount: i32) -> i32 {
        self.balance -= amount;
        self.balance
    }
```
We can test them out back in our `main()` function like so:
```rust
let mut account = Account::new(1, String::from("me"));
```
We declared the `account` as mutable so we can change its balance and then we can do:
```rust
fn main() {
    // do not forget to make bank variable mutable
    let mut bank = Bank::new();
    let mut account = Account::new(1, String::from("me"));

    account.deposit(500);
    account.withdraw(250)

    bank.add_account(account);

    println!("{:#?}", bank);
}
```
So we will then add it to our `bank` and print out the entire `bank`.
```bash
➜  bank git:(master) ✗ cargo run -q
warning: fields `id` and `holder` are never read
 --> src/main.rs:3:5
  |
2 | struct Account {
  |        ------- fields in this struct
3 |     id: u32,
  |     ^^
4 |     balance: i32,
5 |     holder: String,
  |     ^^^^^^
  |
  = note: `Account` has a derived impl for the trait `Debug`, but this is intentionally ignored during dead code analysis
  = note: `#[warn(dead_code)]` on by default

Bank {
    accounts: [
        Account {
            id: 1,
            balance: 250,
            holder: "me",
        },
    ],
}
```


