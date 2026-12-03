
# TypeScript-এ Type Alias এবং Interface-এর মধ্যে পার্থক্য

## Introduction (ভূমিকা)

TypeScript-এ নিজের প্রয়োজন অনুযায়ী নতুন Type তৈরি করতে Type Alias এবং Interface ব্যবহার করা হয়। দুটিই ডেটার গঠন নির্ধারণ করতে এবং কোডের ভুল কমাতে সাহায্য করে। তবে এদের কাজের মধ্যে কিছু পার্থক্য রয়েছে।

## Type Alias কী?

Type Alias তৈরি করতে `type` Keyword ব্যবহার করা হয়। এর মাধ্যমে Primitive, Object, Union এবং Intersection Type তৈরি করা যায়।

## উদাহরণ:

```typescript
type Student = {
    name: string;
    age: number;
};

type MathResult = number | string;
```

এখানে Student একজন শিক্ষার্থীর তথ্য নির্ধারণ করে। অন্যদিকে, MathResult দিয়ে বোঝানো হয়েছে যে Value Number অথবা String হতে পারে।

## Interface কী?

Interface তৈরি করতে `interface` Keyword ব্যবহার করা হয়। এটি মূলত কোনো Object-এর গঠন নির্ধারণ করতে ব্যবহৃত হয়।

## উদাহরণ:

```typescript
interface Developer {
    name: string;
    skill: string;
}

interface FullStackDeveloper extends Developer {
    experience: number;
}
```

এখানে FullStackDeveloper, Developer-এর সব Property পেয়েছে। Interface-এর ক্ষেত্রে `extends` ব্যবহার করে অন্য Interface-এর বৈশিষ্ট্য নেওয়া যায়। একই নামে একাধিক Interface তৈরি করলে TypeScript সেগুলো একসঙ্গে যুক্ত করে। একে Declaration Merging বলা হয়।

## মূল পার্থক্য

Type Alias দিয়ে Primitive, Object, Union এবং Intersection Type তৈরি করা যায়। অন্যদিকে, Interface সাধারণত Object-এর গঠন নির্ধারণে ব্যবহৃত হয়। Type Alias একত্রিত করতে `&` এবং Interface Extend করতে `extends` ব্যবহার করা হয়। Type Alias তৈরির সময় `=` ব্যবহার করতে হয়, কিন্তু Interface-এর ক্ষেত্রে এটি প্রয়োজন হয় না। এছাড়া Interface-এ Declaration Merging করা যায়, কিন্তু Type Alias-এ যায় না।

## কখন কোনটি ব্যবহার করবেন?

Object-এর গঠন, Class-এর Contract এবং Declaration Merging প্রয়োজন হলে Interface ব্যবহার করা ভালো। অন্যদিকে, Union, Primitive এবং জটিল Type তৈরি করতে Type Alias বেশি সুবিধাজনক।

## Conclusion

Type Alias এবং Interface দুটিই TypeScript-এর গুরুত্বপূর্ণ বিষয়। প্রয়োজন অনুযায়ী সঠিকটি ব্যবহার করলে কোড আরও সুন্দর, গোছানো এবং সহজে পরিবর্তনযোগ্য হয়।
