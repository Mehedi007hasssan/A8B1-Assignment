
# Type Narrowing in TypeScript

## Introduction (ভূমিকা)

TypeScript-এ Type Narrowing হলো এমন একটি পদ্ধতি, যার মাধ্যমে কোনো Variable-এর Type আরও নির্দিষ্ট করা যায়। এটি আমাদের Code-কে নিরাপদ রাখতে এবং Type Error কমাতে সাহায্য করে। Type Narrowing করার জন্য `typeof`, `instanceof` এবং `in` Operator ব্যবহার করা যায়।

## typeof Operator কী?

`typeof` Operator দিয়ে কোনো Variable-এর Type পরীক্ষা করা যায়। এটি String, Number এবং Boolean-এর মতো Type চেনার জন্য ব্যবহার করা হয়।

### উদাহরণ:

```typescript
function processValue(value: string | number): void {
    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else {
        console.log(value * 2);
    }
}
```

এখানে Input String হলে বড় হাতের অক্ষরে পরিবর্তন হবে এবং Number হলে দ্বিগুণ হবে।

## instanceof Operator কী?

`instanceof` Operator দিয়ে কোনো Object নির্দিষ্ট Class-এর Instance কি না পরীক্ষা করা যায়।

### উদাহরণ:

```typescript
class Dog {
    bark(): void {
        console.log("Woof!");
    }
}

function makeSound(animal: Dog | Date): void {
    if (animal instanceof Dog) {
        animal.bark();
    }
}
```

এখানে Dog-এর Instance হলে `bark()` Method কাজ করবে।

## in Operator কী?

`in` Operator দিয়ে কোনো Object-এর মধ্যে নির্দিষ্ট Property আছে কি না পরীক্ষা করা যায়।

### উদাহরণ:

```typescript
function getInfo(person: { name: string } | { age: number }): void {
    if ("name" in person) {
        console.log(person.name);
    } else {
        console.log(person.age);
    }
}
```

এখানে `name` Property থাকলে নাম দেখাবে, অন্যথায় `age` দেখাবে।

## Conclusion (উপসংহার)

Type Narrowing TypeScript-এর একটি গুরুত্বপূর্ণ Feature। `typeof`, `instanceof` এবং `in` Operator ব্যবহার করে সহজেই নির্দিষ্ট Type চেনা যায়। ফলে Code আরও নিরাপদ, পরিষ্কার এবং সহজে পরিচালনা করা যায়।
