![](https://private-user-images.githubusercontent.com/13081018/350392815-7bb01551-b4b3-4ba0-93b9-145800b67202.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjEzOTM0MjEsIm5iZiI6MTcyMTM5MzEyMSwicGF0aCI6Ii8xMzA4MTAxOC8zNTAzOTI4MTUtN2JiMDE1NTEtYjRiMy00YmEwLTkzYjktMTQ1ODAwYjY3MjAyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDEyNDUyMVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTA5MGUyNzhlYzU2ZWQ5MThhN2NmYjcwNzk0NjVlNzljNDEwYjBlZmVkNmNhY2NiZDQ5ODQxYzcxYzViZmYzMjYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.pV3Pfw8cHmzJze72r110Lv7jB6EW7OU22lSNwb0lOpI)

When we try to print out our `account` twice in a row, we get this very mysterious error message. This is where we have to start talking about **Ownership**, **Borrowing**, and **Lifetimes**.

![](https://private-user-images.githubusercontent.com/13081018/350395939-c84fb60c-043e-44ef-a868-c420eb4072ce.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjEzOTQxMDIsIm5iZiI6MTcyMTM5MzgwMiwicGF0aCI6Ii8xMzA4MTAxOC8zNTAzOTU5MzktYzg0ZmI2MGMtMDQzZS00NGVmLWE4NjgtYzQyMGViNDA3MmNlLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDEyNTY0MlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTlkMjQ5YWM2NjU3NmM0ODhhNmQ1YWMwNTUzNzc1NWNjODdlYWU1NTE3ZTc0Yzc5Njk4MjU2OGE2ODA0MGU2MDImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.rGR_wCYq621VKmjWZS3SIbld51tVJM1RLecUJDlH_Uc)

These three systems are closely connected to where they are almost the same topic.

Understanding these three systems are challenging, but the benefit is once understood, you mastered 90% of the difficulty in Rust. Everything else is easy.

These three systems dramatically change how you write programs and how you write code, so to some extent you will have to throw away your existing programming knowledge.

Let's dive in!

![](https://private-user-images.githubusercontent.com/13081018/350443562-e96bfc2c-20d2-4422-a653-c92f42550ce9.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE0MDE1NDMsIm5iZiI6MTcyMTQwMTI0MywicGF0aCI6Ii8xMzA4MTAxOC8zNTA0NDM1NjItZTk2YmZjMmMtMjBkMi00NDIyLWE2NTMtYzkyZjQyNTUwY2U5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDE1MDA0M1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTZjNTY3MDZkMzVjYWQ5ZDg1NmU0NjlkMjkxZDAwNzNmMmI1NDJlYTcwZGRhOWI5YTA4YWYyMGNhYmNkMThmY2QmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.mOL-9ftzk-6G5slPkPI8guM0c6oBmlxEhdGjeGWRySw)

Our end goal is to learn these 12 different rules that distill the essence of **owning**, **borrowing** and **lifetimes**.

Let's dive in!(again).

![](https://private-user-images.githubusercontent.com/13081018/350445325-a5ab4cc4-eaae-46c6-a397-39b388687f46.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE0MDE5MTAsIm5iZiI6MTcyMTQwMTYxMCwicGF0aCI6Ii8xMzA4MTAxOC8zNTA0NDUzMjUtYTVhYjRjYzQtZWFhZS00NmM2LWEzOTctMzliMzg4Njg3ZjQ2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDE1MDY1MFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTE3N2YxNDBmOGE4NWY4N2U1OGJlN2I0Y2RiODliZTg3YjQ5NjBlYjEwYzY2ODVhNDVhMmI4ZDIyODZhMGQyMzQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.q1VRDqNzRszhAYGLRit4YXeV12vXZkb3W0bvlAxYBTw)

This blog post makes the argument that the goal of the ownership system in Rust is to limit the ways we can reference and change our data. That will be our working definition of **ownership** and the hope is that this limitation will reduce the number of bugs we put into our program and make our code easier to understand as well. So **ownership** limits the way we reference and change our data.

To really understand what **ownership** does for us, lets do a side project (in JavaScript)!

![](https://private-user-images.githubusercontent.com/13081018/350446561-4b2ce9ca-7139-454c-bdba-a7873125d879.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE0MDIxNzksIm5iZiI6MTcyMTQwMTg3OSwicGF0aCI6Ii8xMzA4MTAxOC8zNTA0NDY1NjEtNGIyY2U5Y2EtNzEzOS00NTRjLWJkYmEtYTc4NzMxMjVkODc5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDE1MTExOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWZiNGEwODc4OTc1MDQyZTRiYTMzNTE2NDk0MjAyZTM2YTgyM2U1NGFiMjc5NWEzNDA0YzI2OTEwNTViYzA4Y2QmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.LvZ35txSx475lXfSBvJBWEdQLs2AFKSYRDKbBE4l-HQ)

The JavaScript version of this program will have a very small bug in it, intentionally. It will be small but nasty and when I rewrite this program in Rust, adding that bug will be completely impossible, so we will not even be able to compile the program. We will quickly learn that the **ownership** system will save us from introducing a bug that can be easily introduced in another programming language.

![](https://private-user-images.githubusercontent.com/13081018/350447569-ef135038-d9ce-4e83-a227-8f16545011d5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE0MDIzOTQsIm5iZiI6MTcyMTQwMjA5NCwicGF0aCI6Ii8xMzA4MTAxOC8zNTA0NDc1NjktZWYxMzUwMzgtZDljZS00ZTgzLWEyMjctOGYxNjU0NTAxMWQ1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDE1MTQ1NFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTkzZmFjYzUzZWM5ODIwOTcxOGFlYjViMDE4NGFiZTY5N2ViZGUxNzUyYWNlZTY4NjhmNGEyNzRjYzNhM2UwYzQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.EiCB3WZXS1JxLPjAqrUyoOyyelcc-laOyQovyZTcUDw)

Here is the sample program, this will model two different cars represented as an object called a `mustang` and the second object will be another type of American car called `camaro`. Both have a **name** property and an **engine** property and for each of them the value of the **engine** will be an object like this: `{ working: true }`.

So we are saying `if car.name == 'Mustang'` change the `car.engine.working` from `true` to `false`.

That's the entire program.

```javascript
const engine = {
  working: true
};

const mustang = {
  name: 'Mustang',
  engine: engine
};

const camaro = {
  name: 'Camaro',
  engine: engine
};

function checkEngine(car) {
  if (car.name === 'Mustang') {
    car.engine.working = false;
  }
}
```

If you are an experienced JavaScript engineer you almost immediately can see the bug, if not, we will go over it.

If I print out `mustang`:

```
engine: {working: true}name: "Mustang"[[Prototype]]: Object
```
I have an engine that starts out as working. If I print out my `camaro`, I yet again have an engine that starts out as working: 

```
{name: 'Camaro', engine: {…}}
engine
: 
{working: true}
name
: 
"Camaro"
[[Prototype]]
: 
Object
```

Exactly what I want.

Now here is the bug, I will call `checkEngine(mustang)` and I get no errors...okay.

Now lets print the `mustang` again and recall that it initially had a working engine.

```

{name: 'Mustang', engine: {…}}
engine
: 
{working: false}
name
: 
"Mustang"
[[Prototype]]
: 
Object
```
Now `working` is changed to `false` and thats good because we passed `mustang` to `checkEngine()` and we wanted to change it to false because its specifically a mustang, but now out of curiosity I will take a look at camaro.

```
camaro
{name: 'Camaro', engine: {…}}
engine
: 
{working: false}
name
: 
"Camaro"
[[Prototype]]
: 
Object
```
Wait a minute, the `camaro` `working` property has been changed to `false`, I did not expect that....that is the bug.

Clearly there is a bug in here, lets look at the next diagram and understand this bug, which is a trivial bug, but it will help us understand what **ownership** is doing for us.

![](https://private-user-images.githubusercontent.com/13081018/350456961-c009bf86-c810-4209-ab9e-101214d5d663.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE0MDQzOTksIm5iZiI6MTcyMTQwNDA5OSwicGF0aCI6Ii8xMzA4MTAxOC8zNTA0NTY5NjEtYzAwOWJmODYtYzgxMC00MjA5LWFiOWUtMTAxMjE0ZDVkNjYzLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDE1NDgxOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWE3NmQ0NDY4NmNhZTA1MzNkOWFkM2NjMzJhOGYzNzZmNDNhNDg0N2ZhMjhjNWRhYjI1N2ViNzM5ZDY3N2EyZmQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.P4HS8pnZnvFPWYvwDlCm9VyudI9ZU1nhTx34ETizja4)

So the real issue is we have our `mustang`, we have our `camaro` but we only made a single `engine` object and so only a single `engine` object exists in memory and so the `mustang` and `camaro` were referring to that same `engine` object. So when we changed the data of `mustang` from true to false that is going to change some data in the mustang but erroneously we are also changing data tied to `camaro` as well and thats why it has working of `false`. Its all because we shared the same data between two objects when we probably did not really mean to.

Let's continue this at [The Goal of Ownership and Borrowing](https://github.com/ldco2016/bank/wiki/The-Goal-of-Ownership-and-Borrowing) Wiki.

Here is Fix #1

![](https://private-user-images.githubusercontent.com/13081018/350496186-bf98fccb-1e2c-42a2-9d28-e6f9e4dce396.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE0MDkxNzYsIm5iZiI6MTcyMTQwODg3NiwicGF0aCI6Ii8xMzA4MTAxOC8zNTA0OTYxODYtYmY5OGZjY2ItMWUyYy00MmEyLTlkMjgtZTZmOWU0ZGNlMzk2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDE3MDc1NlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPThmNjY2NzdiZTRjMzJhOTJkMzFiNDc4MDFkNmEzMjZlMmRiNGQwYjhlNWRlNjUzMmJjZTg4YjUyNmZjYTBiM2EmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.AUnTKl1eNUTb7yWPM4vU12by6zx7qKFu5Z78PNQcWBY)

So with the above we could allow each car to use the same `engine` object but we would prevent that engine object from being updated. We can have the `mustang` and `camaro` object refer to the same `engine` object as long as its **read only**. This may not be the best solution but it definitely would solve the problem.

Fix #2 would be more satisfying and more appropriate:

![](https://private-user-images.githubusercontent.com/13081018/350498743-8a245ce1-2288-499f-81d9-e7b113cab7d5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE0MDk3NTEsIm5iZiI6MTcyMTQwOTQ1MSwicGF0aCI6Ii8xMzA4MTAxOC8zNTA0OTg3NDMtOGEyNDVjZTEtMjI4OC00OTlmLTgxZDktZTdiMTEzY2FiN2Q1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDE3MTczMVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTBiZDI4YzUyYzY5MTA4MzNlYWY3MGM3NTA5MmM3MGE5OGIzZGQ3MzJmYTBkZTM3NTg4M2ZhMGU3ZTE2MTNiZjkmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.K2KHhIj6vVyzyeHsM2bZI_Zvdi-Or9ByEVgMb-PLvBM)

We could simply make two separate engines. This will not cause unexpected updates.

We now have two ways to solve the problem, but they are custom tailored to this example. What lesson can we learn to not make mistakes on future projects no matter what language I use? Are there any rules we can think of to apply to future projects without running into this bug again?

From Fix #1, the rule we can take away is:

![](https://private-user-images.githubusercontent.com/13081018/350499866-a7eb1637-5a3c-4091-92ca-3e2ac79e4996.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE0MDk5NjIsIm5iZiI6MTcyMTQwOTY2MiwicGF0aCI6Ii8xMzA4MTAxOC8zNTA0OTk4NjYtYTdlYjE2MzctNWEzYy00MDkxLTkyY2EtM2UyYWM3OWU0OTk2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDE3MjEwMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTU5NWNiNjRhMjU5ZDYyMmU0ZjI2MzRkNDNjOWU0N2IyOGU2Nzc0YTliYTYyZjFjNDNhN2E0OTFmNThmYTAxMzYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.5RA-SptejZpdQ2SUyxYd2HnYbsTbV4dupfpuSz0-sPE)

We can enforce the rule to allow multiple things as long as it is read-only.

From Fix #2 the rule can be:

![](https://private-user-images.githubusercontent.com/13081018/350500507-9c9cdb0d-cb84-48b7-90f4-d66b3bbdb968.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE0MTAwODMsIm5iZiI6MTcyMTQwOTc4MywicGF0aCI6Ii8xMzA4MTAxOC8zNTA1MDA1MDctOWM5Y2RiMGQtY2I4NC00OGI3LTkwZjQtZDY2YjNiYmRiOTY4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDE3MjMwM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTY1NTU2YWUxNjFjNmFhYTFhOGVmMjNhMGZkNzExM2RlM2M5OGY3MWQyOTljMDY5MTJmYjJmOTk0NmIxMmNmN2EmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.UriRnPooCpCzMTKKYqRYTYzM8gFccnras9EI3a7j34c)

The lesson is subtle, we never get this bug, if we ensure the value can only be updated if there are no read-only references to it. As soon as we have another object that also references the same object, it introduces this bug.

The two above lessons form the basis of the **ownership** and **borrowing** system:

![](https://private-user-images.githubusercontent.com/13081018/350501371-9d5cfc66-b9a3-4ce2-95ec-5f0c5b0ddbe5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjE0MTAyNDksIm5iZiI6MTcyMTQwOTk0OSwicGF0aCI6Ii8xMzA4MTAxOC8zNTA1MDEzNzEtOWQ1Y2ZjNjYtYjlhMy00Y2UyLTk1ZWMtNWYwYzViMGRkYmU1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzE5VDE3MjU0OVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTE3OTQ2OWY0MmY0ZDUyNjFjNDAzM2U5ZmY3ZTRhZDJjNjY3YWFmNWUyZTVjMGZiYWRlYzdlNTY0ODRhYzFlNDUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.ldrcd5L4bGGDeTVTX9VbLTD5ZzUZonXAkfpcC0xKOo4)

The goal of **ownership** and **borrowing** is to annihilate the possibility of seeing the above bug.

Lesson number one is tied to rule 3,5, and 6:











