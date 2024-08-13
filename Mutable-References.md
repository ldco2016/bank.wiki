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



Lets focus on its counterpart which is a writable or mutable reference. Lets start by going over how to change data inside of our application:

Its tedious because whenever we write in some function to change some data we have to remember to always return the value that we updated and when we received that value back we have to reassign it back to the original owner.