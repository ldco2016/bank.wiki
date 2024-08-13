7. Some types of values like numbers, booleans, etc are going to appear to **break the rules of ownership!!**

![](https://private-user-images.githubusercontent.com/13081018/357544312-bd2f484f-32dd-472d-88bc-d63e5095c7ed.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM1NzcwODcsIm5iZiI6MTcyMzU3Njc4NywicGF0aCI6Ii8xMzA4MTAxOC8zNTc1NDQzMTItYmQyZjQ4NGYtMzJkZC00NzJkLTg4YmMtZDYzZTUwOTVjN2VkLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODEzVDE5MTk0N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWM5MDhjZTFiZGQwYTQwNWU2YzcwN2IwYmI4Y2U5NTMyMTRmZmM5NDdkNGQyYjQxMjQxNTRlNmU2YTg4MTU3OWQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.epCcMKY7eSzLpdaek3392LRmmEB4cqUq56O4R78e5CY)

I got an error here because I am trying to make use of a moved value. Initially, this account value is assigned to account here: `let account = Account::new(1, String::from("me"));`, then we moved that value into other account here: `let other_account = account;` and then we tried to use `account` that no longer contains ownership of the value anymore here: `println!("{:#?}", account);`.\, this is classic ownership in action.

Now I will change it up a bit.

```rust
fn main() {
    let num = 5;

    let other_num = num;

    println!("{} {}", num, other_num);
}
```
This does not give me any errors at all, even though its almost identical to the code above it making use of account value that resulted in an error. So this is rule 7 in action. So what is going on behind the scenes here? Whenever you have one of these values that you do something with that you think would cause a move, like assigning to another binding, passing it off to a function, or assigning it to a field on a struct, or putting it into a vector. With these kinds of values, the value is copied instead, which means they just behave like a value in any other programming language:

![](https://private-user-images.githubusercontent.com/13081018/357546558-b297a5c0-d64f-4d77-af56-b55153954e6f.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM1Nzc1NjksIm5iZiI6MTcyMzU3NzI2OSwicGF0aCI6Ii8xMzA4MTAxOC8zNTc1NDY1NTgtYjI5N2E1YzAtZDY0Zi00ZDc3LWFmNTYtYjU1MTUzOTU0ZTZmLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODEzVDE5Mjc0OVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTVjN2RhMWJhMGU2MDMxYjEyZTMxOGUxNjNkMWQ4OGNkMmM4YjY5Y2NjNmJiZjQ4MDg1OGZiNmIwYzk3MTZhMWYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.vk9yVZThAyRpO_9OrixHR5zqcVIS5J3gsNnCEPuiHK0)

So lets illustrate whats going on behind the scenes:

![](https://private-user-images.githubusercontent.com/13081018/357546956-f9b84d11-881c-4474-990d-e0f950a933e8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjM1Nzc2NTcsIm5iZiI6MTcyMzU3NzM1NywicGF0aCI6Ii8xMzA4MTAxOC8zNTc1NDY5NTYtZjliODRkMTEtODgxYy00NDc0LTk5MGQtZTBmOTUwYTkzM2U4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODEzVDE5MjkxN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTFhZDQ5Y2I4ODhkZjliM2YzOTFlMzVhZmVmYjhkYzhkYjI2MjlmYmVkMDU1N2Y4NTY5Y2ViZjc4ODkxOWZjOGYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.sbF3NVQoMftCBhSJMqSKx_9UxnoQLXz82tnCkrHqrKM)



