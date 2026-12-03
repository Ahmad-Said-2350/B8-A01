# TypeScript OOP-তে Access Modifiers-এর ব্যবহার ও কার্যপদ্ধতি

## ভূমিকা

TypeScript-এ Access Modifiers নির্ধারণ করে একটি Class-এর Properties এবং Methods অ্যাপ্লিকেশনের কোন কোন জায়গা থেকে Access করা যাবে। এগুলো Object-Oriented Programming (OOP)-এর অন্যতম গুরুত্বপূর্ণ বৈশিষ্ট্য Encapsulation বাস্তবায়নে সাহায্য করে। TypeScript-এ প্রধানত তিন ধরনের Access Modifiers রয়েছে: `public`, `private` এবং `protected`। এছাড়া `readonly` ব্যবহার করে কোনো Property-কে পুনরায় Assign করা থেকে বিরত রাখা যায়।

## মূল আলোচনা

### ১. Public

`public` Modifier কোনো Property বা Method-কে যেকোনো জায়গা থেকে Access করার অনুমতি দেয়। TypeScript-এ কোনো Modifier উল্লেখ না করলে সেটি স্বয়ংক্রিয়ভাবে `public` হিসেবে বিবেচিত হয়।

```ts
class User {
  public name: string = "Ahmad";
}

const user = new User();
console.log(user.name);
```

### ২. Private

`private` Modifier কোনো Property বা Method-কে শুধুমাত্র যে Class-এর মধ্যে এটি তৈরি করা হয়েছে, সেই Class-এর মধ্যেই সীমাবদ্ধ রাখে। Class-এর বাইরে থেকে এটি সরাসরি Access করা যায় না।

```ts
class BankAccount {
  private balance: number = 5000;

  getBalance(): number {
    return this.balance;
  }
}

const account = new BankAccount();
console.log(account.getBalance());
```

### ৩. Protected

`protected` Modifier কোনো Property বা Method-কে মূল Class এবং তার Subclass-এর মধ্যে Access করার অনুমতি দেয়। তবে Class-এর বাইরের কোনো Instance থেকে এটি সরাসরি Access করা যায় না।

```ts
class Animal {
  protected sound: string = "Generic sound";
}

class Dog extends Animal {
  makeSound() {
    return this.sound;
  }
}
```

### ৪. Readonly

`readonly` Modifier কোনো Property-কে একবার Initialize করার পর পুনরায় Assign করা থেকে বিরত রাখে। Property Declaration-এর সময় অথবা Constructor-এর মধ্যে এর Value নির্ধারণ করা যায়।

```ts
class BankAccount {
  readonly id: number;
  private balance: number;

  constructor(id: number, balance: number) {
    this.id = id;
    this.balance = balance;
  }
}
```

## উপসংহার

Access Modifiers ডেটার Accessibility নিয়ন্ত্রণের মাধ্যমে TypeScript Application-কে আরও সুসংগঠিত, নিরাপদ এবং Maintainable করে তোলে। প্রয়োজন অনুযায়ী `public` ব্যবহার করা হয় সাধারণ Access-এর জন্য, `private` ব্যবহার করা হয় Internal Data সুরক্ষিত রাখতে, `protected` ব্যবহার করা হয় Inheritance-এর ক্ষেত্রে এবং `readonly` ব্যবহার করা হয় কোনো Value পুনরায় Assign করা প্রতিরোধ করতে।