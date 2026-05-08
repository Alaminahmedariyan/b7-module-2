# Module 2 — TypeScript Advanced Types

এই রিপোজিটরিতে TypeScript-এর Advanced Types-এর সব topic বাংলায় ব্যাখ্যা করা হয়েছে।

---

## যা যা শেখা হয়েছে

| Topic | কী কাজ করে |
|---|---|
| Type Assertion | TypeScript-কে manually type বলে দেওয়া |
| Interface | Object-এর structure বা blueprint তৈরি করা |
| Generics | Flexible এবং reusable type লেখা |
| Generics with Interface | Interface-এ generic ব্যবহার করা |
| Generics with Function | Function-এ একাধিক generic ব্যবহার করা |
| Constraint | Generic-এ নির্দিষ্ট type-এর সীমা বেঁধে দেওয়া |
| keyof Constraint | Object-এর valid key দিয়ে Generic সীমাবদ্ধ রাখা |
| Enum | Related constant-এর group তৈরি করা |
| as const | Readonly literal object বানানো |
| Conditional Type | Condition-এর উপর নির্ভর করে type ঠিক করা |
| Mapped Type | Existing type-এর সব property ঘুরে নতুন type বানানো |
| Utility Types | Built-in helper types যেমন Partial, Pick, Omit |

---

## Topic গুলো বিস্তারিত

### Type Assertion
TypeScript নিজে type বুঝতে না পারলে `as` keyword দিয়ে manually বলে দেওয়া যায়।
```typescript
const input = document.getElementById("username") as HTMLInputElement;
```

### Interface
Object-এর structure আগে থেকে define করে রাখা। `extends` দিয়ে আরেকটি interface থেকে inherit করা যায়।
```typescript
interface User {
  id: number;
  name: string;
}
```

### Generics
Type আগে fix না করে ব্যবহারের সময় বলে দেওয়া যায়। এতে একই function বা interface বিভিন্ন type-এ কাজ করে।
```typescript
function getFirst<T>(arr: T[]): T {
  return arr[0];
}
```

### Constraint
Generic-এ যেকোনো type না নিয়ে শুধু নির্দিষ্ট ধরনের type নেওয়ার জন্য `extends` ব্যবহার করা হয়।
```typescript
function getLength<T extends { length: number }>(arg: T): number {
  return arg.length;
}
```

### keyof Constraint
Object-এর valid key ছাড়া অন্য কিছু দিলে TypeScript error দেবে।
```typescript
function getValue<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
```

### Enum
Fixed কিছু value-এর group বানাতে enum ব্যবহার হয়। String enum সবচেয়ে বেশি ব্যবহার হয়।
```typescript
enum OrderStatus {
  Pending = "PENDING",
  Delivered = "DELIVERED",
}
```

### as const
Enum-এর সহজ বিকল্প। Object-এর সব value readonly এবং exact literal type হয়ে যায়।
```typescript
const Direction = { Up: "UP", Down: "DOWN" } as const;
```

### Conditional Type
Condition-এর উপর ভিত্তি করে type ঠিক হয়। দেখতে ternary operator-এর মতো।
```typescript
type IsString<T> = T extends string ? "yes" : "no";
```

### Mapped Type
Existing type-এর সব property ঘুরে ঘুরে নতুন type তৈরি করা যায়।
```typescript
type MyPartial<T> = { [K in keyof T]?: T[K] };
```

### Utility Types
TypeScript-এর built-in helper types যেগুলো আলাদা লেখার দরকার নেই।

| Utility Type | কাজ |
|---|---|
| `Partial<T>` | সব property optional করে |
| `Required<T>` | সব property required করে |
| `Readonly<T>` | সব property readonly করে |
| `Pick<T, K>` | নির্দিষ্ট property নেয় |
| `Omit<T, K>` | নির্দিষ্ট property বাদ দেয় |
| `Record<K, V>` | Key-value mapping বানায় |
| `Exclude<T, U>` | Union থেকে কিছু বাদ দেয় |
| `ReturnType<T>` | Function-এর return type বের করে |

---

## কোড চালানোর নিয়ম

```bash
npx ts-node index.ts
```