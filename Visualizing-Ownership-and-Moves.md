At the top is the simplified version and at the bottom is the full version of these rules.

![](https://private-user-images.githubusercontent.com/13081018/352774914-885c5b4f-2dad-4d22-b90b-c9a4803c9084.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIxMTA4MTcsIm5iZiI6MTcyMjExMDUxNywicGF0aCI6Ii8xMzA4MTAxOC8zNTI3NzQ5MTQtODg1YzViNGYtMmRhZC00ZDIyLWI5MGItYzlhNDgwM2M5MDg0LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzI3VDIwMDE1N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWMzODZjZjFhYTBjNzIyY2UzZWM4ZjQxYzVkNTg3OTUzZDcwODZlZjQyNWE3NDA5YzVmMGE4MTJlMzM4YzZhZWYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.wmcingAiCkYfm-bceukWVY8PQW0BZ6WwAtx2A90ZZO4)

The owner can be an argument, a struct, a vector or any data structure that can contain a value, can be an owner.

Whenever we take a value out of one owner and pass it to another variable or assign the value to any kind of data structure that will move the value from the old owner. 

Lets write out some code snippets and a corresponding diagram to visualize a lot of these cases.

![](https://private-user-images.githubusercontent.com/13081018/352775078-d912b09f-f5f1-46aa-ba73-574c25b67f29.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIxMTEwODIsIm5iZiI6MTcyMjExMDc4MiwicGF0aCI6Ii8xMzA4MTAxOC8zNTI3NzUwNzgtZDkxMmIwOWYtZjVmMS00NmFhLWJhNzMtNTc0YzI1YjY3ZjI5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzI3VDIwMDYyMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTljNzNkN2JmY2YzMGFhMjRjMmRkNGQ4YmQ4MTMzMWQ1ZjViYTc2YWZlY2I5ZjBiZTY3NWY3ZTM3NjU1YWFkZDAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.NqbyN4xIlrYgW0btAfWoogCmp81-uzbIjeGgm9-EJ90)

The **'account' binding** is the owner of the **'Account' value**

![](https://private-user-images.githubusercontent.com/13081018/352775127-0d3b5f41-137e-4ce0-84de-a9979e14c914.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIxMTExNDksIm5iZiI6MTcyMjExMDg0OSwicGF0aCI6Ii8xMzA4MTAxOC8zNTI3NzUxMjctMGQzYjVmNDEtMTM3ZS00Y2UwLTg0ZGUtYTk5NzllMTRjOTE0LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzI3VDIwMDcyOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWMzNDkyMmZmOTFlZDMwZmY4ZTc1MDg3MDU1MmQ5YjE1Yjg5NjU4NTUyMjcyZjIyOTdiY2E4MmYwMWMxYWY5ZGUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.SpdW1cC5uqehqCtlsbfBxyIokiXYvbDUIGDvUp9bYjE)

THen we call `print_account(account);` and pass in the account binding and so we take that value and move it to the **'print_account' function #1** and now it shows up there as the `account` argument.

Back inside the `main()` function, the next line of code is to call `print_account(account);` again and we are going to again reference the account binding. And so we say I want to use whatever value the **'account' binding** is owning, but there is NO VALUE! there.

We can have owners that are function arguments, in addition to other kinds of data structures. Lets look at the case where the owner is a data structure right now.

![](https://private-user-images.githubusercontent.com/13081018/352781280-abbaa12d-52ff-4b4e-bb27-08ce1f75a8dd.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIxMjI5ODAsIm5iZiI6MTcyMjEyMjY4MCwicGF0aCI6Ii8xMzA4MTAxOC8zNTI3ODEyODAtYWJiYWExMmQtNTJmZi00YjRlLWJiMjctMDhjZTFmNzVhOGRkLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzI3VDIzMjQ0MFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWE0N2Y4OTdlOTBjMDg1MTRiMzJhMGI5MzE4YjBhNDkzYzhkNzZhM2FiMTI3MjI4MTQxOWY3NGEzMzM3OTUwN2EmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.w6psRGFlzHQGY4iMKFuqdidV_9GEflXBivPU6YiYE3o)

This time its a bit more confusing and more complicated, because we have a value that is going to be the owner of another value. So lets break this down and think about what is happening behind the scenes.  

![](https://private-user-images.githubusercontent.com/13081018/352781607-e1f5313c-1232-4c96-8036-2d2256db45bb.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIxMjM3NzQsIm5iZiI6MTcyMjEyMzQ3NCwicGF0aCI6Ii8xMzA4MTAxOC8zNTI3ODE2MDctZTFmNTMxM2MtMTIzMi00Yzk2LTgwMzYtMmQyMjU2ZGI0NWJiLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzI3VDIzMzc1NFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWZjZjYwMjkxODc0NzJhYzRkODMyNDkwYjFjZGRjZTZkN2Y3ZWE3NmNlOTkyZTA4YjVhY2IwMTc2ZjBhNWZhNTImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.HeiiyXdw983AEpWt76se2lL--xe2gyVltLCMg_qO6Ko)

We're making a brand new account and assign that value to the **'account' binding**. THen on the next line of code we create a new vector and inside that vector we take ownership of the account value and so we move the **Account Value** and moving it into the vector and so now we take that entire value and assign it to `list_of_accounts`. So the vector of account value is being moved it to the `list_of_accounts` binding and then when we try to list the `accounts` its a reference to `'account' binding` and there is **NO VALUE** there.

![](https://private-user-images.githubusercontent.com/13081018/352781768-04341f03-386a-467b-838f-cd7ca58f5936.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIxMjQwODYsIm5iZiI6MTcyMjEyMzc4NiwicGF0aCI6Ii8xMzA4MTAxOC8zNTI3ODE3NjgtMDQzNDFmMDMtMzg2YS00NjdiLTgzOGYtY2Q3Y2E1OGY1OTM2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzI3VDIzNDMwNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTJjZjQzYmM5Y2ExYzk4MGVjYjIyNDk3MTZiM2U0NzJhZjJiMWYwYWNmNzlmNDM4MzBlYjI0MzBiY2Y0MTAyNDgmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.KhWSRKBxEjMNuZJUIXhTxLG3pUQFSZjuj-D4Z6q16y8)

So on the first line of code we make a new value with `Bank::new()` and this is a struct and a field on a struct can own values. We also intialized a brand new vector of accounts, so you can imagine that on the first line of code we end up with a `bank` value that has an accounts field that is the owner of this vector of accounts value: **Vec<Accounts>Value**.

![](https://private-user-images.githubusercontent.com/13081018/352783248-41a5e2c2-733d-4f4e-ad12-012ba26f293a.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIxMjc0NjMsIm5iZiI6MTcyMjEyNzE2MywicGF0aCI6Ii8xMzA4MTAxOC8zNTI3ODMyNDgtNDFhNWUyYzItNzMzZC00ZjRlLWFkMTItMDEyYmEyNmYyOTNhLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzI4VDAwMzkyM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTEzNjY2MDg5M2ViMjYxNThhNDcyNzA1MDVmMmZhNmU5Y2VlODE3OWVhNzdlODRiNTQwM2ZjZTI3ZWIyNmMzNGImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.qCdOtQu6Km_-6CplQzniqBshABHt-9HhTVJsOeBXQWE)

So now `bank` is the owner of **Bank Value**

So now we go to the `bank` binding and look at the value it owns, which is **Vec<Account>Value** and with the second line we are now saying we want to move it to **'accounts' binding**. Then on the next line we look at `bank.accounts`, which is looking at the **'bank' binding**, specifically at the **'accounts' field** and **NO VALUE** and so we end up getting an error. So just about everything can own a value, not just variables, but a field on a struct, a vector can own a value.

![](https://private-user-images.githubusercontent.com/13081018/352785406-86eca63d-c981-406f-b51c-312fb13d781d.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIxMzIzNTAsIm5iZiI6MTcyMjEzMjA1MCwicGF0aCI6Ii8xMzA4MTAxOC8zNTI3ODU0MDYtODZlY2E2M2QtYzk4MS00MDZmLWI1MWMtMzEyZmIxM2Q3ODFkLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzI4VDAyMDA1MFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTZkMmM3MDdiNjg4YjI5NzFkN2YyMGQ3MWM3YmY1OGM4ZDk2YTQ1MWY2OGEyMzk1MmI0NDJhOTUzMjZhMDIzNDUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.anS6lzG7XYUx_O3mWW2EYUNx5IehIaU49xgOilWGwcU)

As usual on the first line we are creating a brand new value and a string value as well and we eventually get back an account value. So we take the **String Value** and put it into the new function and get back the **Account Value** that is a struct that has a `holder` field.

![](https://private-user-images.githubusercontent.com/13081018/352785523-072d0ed4-7c8d-41a9-961c-43d3cbdb56d0.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIxMzI1OTQsIm5iZiI6MTcyMjEzMjI5NCwicGF0aCI6Ii8xMzA4MTAxOC8zNTI3ODU1MjMtMDcyZDBlZDQtN2M4ZC00MWE5LTk2MWMtNDNkM2NiZGI1NmQwLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzI4VDAyMDQ1NFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTM5OGE1MzM0OWM2MWU5M2FjMTdlOGIyODBmNTUyNmEzNzFlMDczNzc3OWE5ZmFjNmMzMTM4MWMxMzkxYWRlODMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.3ehA7wNlHvULVWsjl_IgTp1ued02jdm5W8m0eoeg17w)

So we take the entire **Account Value** and assign it to **'account' binding**. Then on the next line we call `print_account(account);` and we pass in whatever value is owned by the account binding so it moves down to **'print_account' function**. And then finally the print line statement we are looking at whatever is currently being held by the account binding but there is nothing there.

![](https://private-user-images.githubusercontent.com/13081018/352785750-309d5ec7-d6b8-4c67-8d45-e4a1d0c2a8c9.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIxMzMwMjAsIm5iZiI6MTcyMjEzMjcyMCwicGF0aCI6Ii8xMzA4MTAxOC8zNTI3ODU3NTAtMzA5ZDVlYzctZDZiOC00YzY3LThkNDUtZTRhMWQwYzJhOGM5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzI4VDAyMTIwMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTFiZjliMmU1M2IyOWQwMmM0YzUyOWFjOTI4MWFmNjgyZGMzMTliZTJmNzUxNWEyZDhiYWQ5YzNjNDJkNTgxNzgmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.lgLdHOZJ4vofwaD41dDmaHNkwSxacbDe9mqUB8lEiBk)

Now we are taking one field off this struct and moving it to the `print_holder()` function and we tried to move the entire original `account` struct.

![](https://private-user-images.githubusercontent.com/13081018/352785809-cca9545e-1b77-495e-8d25-b99d999b40fa.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIxMzMxNDAsIm5iZiI6MTcyMjEzMjg0MCwicGF0aCI6Ii8xMzA4MTAxOC8zNTI3ODU4MDktY2NhOTU0NWUtMWI3Ny00OTVlLThkMjUtYjk5ZDk5OWI0MGZhLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MjglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzI4VDAyMTQwMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWJjZjJmNmQ2YmQzOTUyNWE2Mzk4NjkyMWMzNjFjOGYwZGFiMzYyNGI2MDBlNDY1YTJhMTQ2MWFlNmE1Zjk1ODYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.Q85F2rzZxGueysGRhD4SOuIoBdhHCQoO8ghObttd_b0)

So once again we create our value, a String value that we place inside the `Account` struct and then take that entire value and assign it to the **'account' binding**. Then on the next line down we call `print_holder(account.holder);`. We can imagine that we are going to the **account binding** and whatever value is owned by that and looking at the `holder` field and whatever value is there we move it to **print_holder function**. Then on the next line when we call `print_account(account);`, we still have a value inside the **account binding** with the **holder field**, its just that a portion has already been moved out and you might think that this kind of works but Rust does not want you to use values that have been partially moved.

So when we try to print `account` they see a value there but does it have all its required fields? No, we removed a portion of it.

We moved a part of the data out so we cannot use this entire thing.

There is a lot of variation and a lot of corner cases and we have to visualize it like in this wiki. It will go a long way towards helping understand ownership.











