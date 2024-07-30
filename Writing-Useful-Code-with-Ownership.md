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

![](https://private-user-images.githubusercontent.com/13081018/353456885-22be921e-5d09-4606-bd02-2d4395d49d1b.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIzNDI5MDAsIm5iZiI6MTcyMjM0MjYwMCwicGF0aCI6Ii8xMzA4MTAxOC8zNTM0NTY4ODUtMjJiZTkyMWUtNWQwOS00NjA2LWJkMDItMmQ0Mzk1ZDQ5ZDFiLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MzAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzMwVDEyMzAwMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTY3ZmI0MzMyOTQ0NzYwNGNlMjE0NWVjYWMxMGRkOWZlNjZmOWY2MGFiYmM0OTBhZjJlYTdjOTc1MDY1MWU2YTImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.y6cm5WljLUuPL30T4xdotARRCRKY10864ZQQFpMafXY)

We immediately assigned the value to **account binding**. 

We moved ownership of **Account value** to **print_account function #1**. When `print_account()` runs it makes use of that value in some kind of way and when its done it returns the value and we assign it back to the **account binding**, then the second `print_account` makes use of that value and then it gets returned again to **account binding**. Finally, its the print line so we try to print out the account binding, it takes a look at it and sure enough we have a value there, but having to make all our functions return the value they received would be super tedious and not the best in the world. 

There is a better way to handle all this stuff and thats the borrowing system.



