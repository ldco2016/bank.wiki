We can make use of the ampersand operator to make use of a read-only reference.

```rust
fn main() {
    let account = Account::new(1, String::from("me"));

    let account_ref1 = &account;
    let account_ref2 = &account;

    let other_account = account;

    print_account(account_ref1);
    print_account(account_ref2);

    println!("{:#?}", account);
}
```

![](https://private-user-images.githubusercontent.com/13081018/357520362-afc43663-1aa0-47ca-9de1-bea4d5defd26.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM1NzI2NDAsIm5iZiI6MTcyMzU3MjM0MCwicGF0aCI6Ii8xMzA4MTAxOC8zNTc1MjAzNjItYWZjNDM2NjMtMWFhMC00N2NhLTlkZTEtYmVhNGQ1ZGVmZDI2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODEzVDE4MDU0MFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTVjNGZiZWQxMjM5N2NkYjE2NjIzMzY4MWFmZjg4YWZiZTRmNmIyMTA4ZGY0NzFmNDJlOWNhM2RjMTc2ZDU5ZjEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.iNRAzO8wm9VUOEdc_yjxGOwDdKYfYqDEEcVz3nQLOws)

So this is an example of a way to do things thats is tedious, so I do not recommend the above.



Lets focus on its counterpart which is a writable or mutable reference. Lets start by going over how to change data inside of our application.

Its tedious because whenever we write in some function to change some data we have to remember to always return the value that we updated and when we received that value back we have to reassign it back to the original owner.

A better way would be to use a writable reference, also known as a mutable reference.

This is how we indicate the type of mutable reference:

```rust
fn change_account(account: &mut Account) {}

fn main() {
    let mut account = Account::new(1, String::from("me"));
```
Now, inside of `change_account` we can change the `Account` as much as we want like so:

```rust
fn change_account(account: &mut Account) {
    account.balance = 10;
}

fn main() {
    let mut account = Account::new(1, String::from("me"));

    println!("{:#?}", account);
}
```
We can also make use of a mutable reference to access or read data out of this as well, like so:

```rust
fn change_account(account: &mut Account) {
    account.balance = 10;

    println!("{}", account.holder);
}
```
In this case, I don't actually want to do a print, but instead back inside of main I will call `change_account()` and ensure I pass in a mutable reference like so:

```rust
fn change_account(account: &mut Account) {
    account.balance = 10;
}

fn main() {
    let mut account = Account::new(1, String::from("me"));

    change_account(&mut account);

    println!("{:#?}", account);
}
```
Now I can change over to my terminal and run this with `cargo run -q`:

```
warning: function `print_account` is never used
  --> src/main.rs:29:4
   |
29 | fn print_account(account: &Account) {
   |    ^^^^^^^^^^^^^

Account {
    id: 1,
    balance: 10,
    holder: "me",
}
```
And you can see I did successfully update the balance to be `10`.

Let's take a look at a couple of diagrams around mutable references and some rules around them:

![](https://private-user-images.githubusercontent.com/13081018/357528187-e0bc7364-89fb-495e-bb2a-7877b366b16c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM1NzM3MDAsIm5iZiI6MTcyMzU3MzQwMCwicGF0aCI6Ii8xMzA4MTAxOC8zNTc1MjgxODctZTBiYzczNjQtODlmYi00OTVlLWJiMmEtNzg3N2IzNjZiMTZjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODEzVDE4MjMyMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTQxNmY1YzYwZDk3YTM4MDBiMDhmMzlhNDNiYTBlZTgzZDZiOTE2ZjdlZjVkY2IyYjBlNTdhNjRiYjk4YzM1ZDQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.o4eXJJrY-Y22GR4BH1XDDC34glDGOfcHPT3O0su7ZVA)

The first thing to really understand here is that we can make use of mutable refs to read or to change a value without moving it. The most common case is any time you make a helper function to change the input value in some way.

So anytime you feel like you want to make a value, you want to change the value somewhere else in your codebase, but moving the value would be tedious, well, you are in a scenario where using a mutable reference would be a good idea. Just like readable references, there are a couple of rules we need to know.

5. We can only make a writeable (mutable) reference to a value if there are **no read-only references currently in use**. So if you have any other read-only references in use, you will get an error if you also try to write a mutable reference at the same time. Here is an example to illustrate:

![](https://private-user-images.githubusercontent.com/13081018/357530262-275032d3-8f38-4ac9-97d5-472c7c63dda7.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM1NzQwMjUsIm5iZiI6MTcyMzU3MzcyNSwicGF0aCI6Ii8xMzA4MTAxOC8zNTc1MzAyNjItMjc1MDMyZDMtOGYzOC00YWM5LTk3ZDUtNDcyYzdjNjNkZGE3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODEzVDE4Mjg0NVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTk5YzE1ZGJkY2ViOWFlZjkzY2UyZGVlMzljYTczYTA3MmExNTY3MjlhN2Y1MzE2NTI5MGQ1ZDZlNGFhNDBkY2ImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.3AzgDQRsqXh-9L5KkcXWSZDXCT5_LXQ73e0rdbiQpRY)

I get the error because I have created a read-only or "immutable" ref here: `let account_ref = &account;` and simultaneously, in-memory I tried to have a mutable reference here: `change_account(&mut account);` and that is simply not allowed so we end up getting an error.

5. We can only make a writeable (mutable) reference to a value if there are **no read-only references currently in use**. So if you have any other read-only references in use, you will get an error if you also try to write a mutable reference at the same time. We can only make one mutable ref to a value at a time.

So even if I change the immutable one to mutable, I still get an error because we are only allowed one mutable reference at a time in-memory:

![](https://private-user-images.githubusercontent.com/13081018/357531987-b1241be1-067f-42ac-946d-29753f9aa19b.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM1NzQzNDIsIm5iZiI6MTcyMzU3NDA0MiwicGF0aCI6Ii8xMzA4MTAxOC8zNTc1MzE5ODctYjEyNDFiZTEtMDY3Zi00MmFjLTk0NmQtMjk3NTNmOWFhMTliLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODEzVDE4MzQwMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTk5ZmM5YjQwYTIwZDkxNWNhMzk1MmU5MDBiODY2NWQyZDA4MzA2ODRlM2E3ODdkOGQ2YzM2YmEzNTI3OGEzNTYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.0Z4KCxBvQ-Mx_kvUmB8_iyd16KKmNpY2zXzEmsANyCw)

Now rule number 6:

6. We cannot mutate a value using the owner when any reference to the value exists. Here is an example:

```rust
fn main() {
    let mut account = Account::new(1, String::from("me"));

    println!("{:#?}", account);
}
```
In this case, we can absolutely change the value because we used the `mut` key word and we do not have to make a mutable reference, we can use the owner and the current owner is `account` and so if we want to change the value, we can do the following:

```rust
fn main() {
    let mut account = Account::new(1, String::from("me"));

    account.balance = 10;

    println!("{:#?}", account);
}
```

This will not give me any errors. The issue comes into play when I try to change that value while a reference still exists. Here is an example of breaking rule 6.

![](https://private-user-images.githubusercontent.com/13081018/357533379-11378d95-0cbe-436b-9125-eda07ab8d94e.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM1NzQ2NTQsIm5iZiI6MTcyMzU3NDM1NCwicGF0aCI6Ii8xMzA4MTAxOC8zNTc1MzMzNzktMTEzNzhkOTUtMGNiZS00MzZiLTkxMjUtZWRhMDdhYjhkOTRlLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODEzVDE4MzkxNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTdlODRjMzBlYmI1OWNhMTllOGUwMTRiZmM5NDY3NmE4NTJhMDk5YTJmMzk2YTIzODU4MGFiNWM4MGJjMmZkOTkmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.2MTpEqhfeEsMeBhaGIYbbYH7BO81mPMzS4iBw5DH8ww)

I got this error because I made a mutable reference and then tried changing the value using the current owner of the value and thats not allowed.

It all comes back to this idea, whenever in doubt, **Rust wants to minimize unexpected updates to data.**

The above qualifies as an unexpected update. If you are `account_ref`, waiting to get called here: `change_account(account_ref);`, in between being declared and used, the account was changed.





