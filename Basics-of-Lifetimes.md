#### Lifetimes
Refers to how long an owner/reference exists - before Rust decides to reclaim the memory it was using.

#### Generic Lifetimes/Lifetime Annotations - Extra syntax added in to clarify relationship between different lifetimes.

1. Every value is 'owned' by a single variable, argument, struct, vector, etc at a time.
2. When an owner goes out of scope, the value owned by it is __dropped__ (cleaned up in memory).

```Rust
fn make_and_print_account() {
    let account = Account::new(1, String::from("me"));

    println!("{:#?}", account);
}

fn main() {
    make_and_print_account();
}
```
Here is a case of When an owner goes out of scope, the value owned by it is __dropped__ (cleaned up in memory).

1. There cant be references to a value when its owner goes out of scope.
2. References to a value can't outlive the value they refer to.

![](https://private-user-images.githubusercontent.com/13081018/358639175-eeb15a4a-3076-4a87-8e97-4ffcce8b528e.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM4MjM2NjAsIm5iZiI6MTcyMzgyMzM2MCwicGF0aCI6Ii8xMzA4MTAxOC8zNTg2MzkxNzUtZWViMTVhNGEtMzA3Ni00YTg3LThlOTctNGZmY2NlOGI1MjhlLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODE2VDE1NDkyMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWVhZjZiYjFhNTY3MmIyNmFiMDhkZDUwNjhiNDA5NDIxNmVhYmY2MWJkMjlmMzM0NGRhMjBlN2ZjMDAyZThiZDAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.Wd59DP8zNOfvzp_utyqL65eWs_atxei-9igNEU3DV3Q)

At compile time, Rust will ensure that you cannot return a reference to a value that is about to go out of scope.


