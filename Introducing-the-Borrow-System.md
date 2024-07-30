We are making a new **Account value** and initially assigning it to the **account binding**.

![](https://private-user-images.githubusercontent.com/13081018/353469264-69a3aeaf-e8a8-4d80-92cf-1aeff46ce537.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjIzNDUyMTAsIm5iZiI6MTcyMjM0NDkxMCwicGF0aCI6Ii8xMzA4MTAxOC8zNTM0NjkyNjQtNjlhM2FlYWYtZThhOC00ZDgwLTkyY2YtMWFlZmY0NmNlNTM3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MzAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzMwVDEzMDgzMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWE1ZDNlZTdlODUxMTZjNDAwM2Q0YWE2ODhiYTMzOTBiYjM5M2NhNDliYWE3N2JkNDVmNzRjOGVmMTFiMTA1YTImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.A73SqPoGyNf3MeyCQEg76tiyb-n090hhgvvD_PrGOxs)

The ampersand is the operator that allows us to get reference to a value. So when we put in `&Account` that is creating a new value called a reference and its going to point at the original account value and then take the reference and pass it to `print_account` function.

Finally, we do a print line statement to print out whatever value the **account binding** currently owns and we do still have a value there, so no issue from Rust.

