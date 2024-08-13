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

Lets focus on its counterpart which is a writable or mutable reference. Lets start by going over how to change data inside of our application: