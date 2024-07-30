How do we get to print this twice without running into ownership issues?
![](https://private-user-images.githubusercontent.com/13081018/353269472-31141ab8-2d9f-40cf-9934-f618fbc29458.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIyOTkyMjksIm5iZiI6MTcyMjI5ODkyOSwicGF0aCI6Ii8xMzA4MTAxOC8zNTMyNjk0NzItMzExNDFhYjgtMmQ5Zi00MGNmLTk5MzQtZjYxOGZiYzI5NDU4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MzAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzMwVDAwMjIwOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWMwMWU2MDdjMDY5NGUwMTBjODc5MWIwODIzNTI4OTNmZTM1NDFiMGIzMGE2ZDdhZmMyNTZlNWRmYWM1OWVlMTMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.r2yLcfW2JH8MuHjmvaHwMxpxFthcj1T8JgZx4jhW4r8)

```rust
fn print_account(account: Account) -> Account {
    println!("{:#?}", account);
    account
}

fn print_holder(holder: String) {
    println!("{}", holder);
}

fn main() {
    let mut account = Account::new(1, String::from("me"));

    account = print_account(account);
    account = print_account(account);

    println!("{:#?}", account)
}
```

So I can retain access or still have a hold on my value and do a separate print and everything works just fine. 

