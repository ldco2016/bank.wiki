With every **function** we write in Rust, we need to think about whether we are **receiving values or refs!**

With every **data structure** we define, we need to think about whether we are **storing values or refs!**

### Bank
Add an account to the list of accounts.
#### Method or Assoc Func?
Method
#### Name
`add_account()`
#### Args
So the question for this one is, is it going to be an account value? `account:Account`, is it going to be a reference to an account? `account: &Account`, or is it going to be a mutable reference to an account: `account: &mut Account`. All three could be potentially viable depending upon what we are trying to achieve inside this function.
1[]()

