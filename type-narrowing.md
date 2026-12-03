# TypeScript-এ Type Narrowing: ধারণা, ব্যবহার ও বাস্তব উদাহরণ

## ভূমিকা

Type Narrowing হলো TypeScript-এর এমন একটি Feature, যার মাধ্যমে নির্দিষ্ট Code Block-এর মধ্যে কোনো Variable-এর সম্ভাব্য Type আরও নির্দিষ্ট করা যায়। Union Types ব্যবহার করার সময় একটি Variable একাধিক ধরনের Value গ্রহণ করতে পারে। TypeScript-এর Control Flow Analysis বিভিন্ন Conditional Check-এর মাধ্যমে Variable-এর প্রকৃত Type নির্ধারণ করতে সাহায্য করে। ফলে অপ্রয়োজনীয় Type Assertion ছাড়াই আরও নিরাপদ ও নির্ভরযোগ্য Code লেখা সম্ভব হয়।

## মূল আলোচনা

### ১. typeof Operator

`typeof` Operator ব্যবহার করে কোনো Value-এর Primitive Type পরীক্ষা করা যায়। TypeScript এই Condition-এর ভিত্তিতে Variable-এর Type Narrow করে।

```ts
function describe(value: string | number): string {
  if (typeof value === "string") {
    return value.toUpperCase();
  }

  return value.toFixed(2);
}
```

এখানে TypeScript বুঝতে পারে যে `if` Block-এর মধ্যে `value` একটি String এবং Block-এর বাইরে এটি একটি Number।

### ২. instanceof Operator

`instanceof` Operator ব্যবহার করে কোনো Object নির্দিষ্ট Class বা Constructor-এর Instance কি না, তা পরীক্ষা করা যায়। Class-based Object নিয়ে কাজ করার সময় এটি বিশেষভাবে কার্যকর।

```ts
class Car {
  drive() {
    return "Driving a car";
  }
}

class Bike {
  ride() {
    return "Riding a bike";
  }
}

function start(vehicle: Car | Bike) {
  if (vehicle instanceof Car) {
    return vehicle.drive();
  }

  return vehicle.ride();
}
```

এখানে Condition-এর ভিত্তিতে TypeScript বুঝতে পারে `vehicle` হলো `Car` নাকি `Bike`।

### ৩. in Operator

`in` Operator ব্যবহার করে কোনো Object-এর মধ্যে নির্দিষ্ট Property রয়েছে কি না, তা পরীক্ষা করা যায়। Object-এর Union Types Narrow করার ক্ষেত্রে এটি বেশ কার্যকর।

```ts
type Admin = {
  name: string;
  permissions: string[];
};

type Customer = {
  name: string;
  purchaseHistory: number;
};

function getDetails(user: Admin | Customer) {
  if ("permissions" in user) {
    return user.permissions;
  }

  return user.purchaseHistory;
}
```

এখানে `permissions` Property থাকার ভিত্তিতে TypeScript Object-টিকে `Admin` অথবা `Customer` হিসেবে শনাক্ত করতে পারে।

## উপসংহার

Type Narrowing কোনো Variable-এর প্রকৃত Type নির্ধারণের মাধ্যমে Type Safety বৃদ্ধি করে এবং সম্ভাব্য Runtime Error কমাতে সাহায্য করে। `typeof`, `instanceof` এবং `in` Operator-এর সঠিক ব্যবহার Code-কে আরও Readable, Predictable এবং Maintainable করে তোলে।