# Module 2 — TypeScript Advanced Types

> সব topic বাংলায় ব্যাখ্যা করা হয়েছে। Code example গুলো English-এ।

---

## 2-1 Type Assertion

### এটা কী?

**Type Assertion** মানে TypeScript-কে বলা — "আমি জানি এই variable-এর type কী, তুমি আমাকে বিশ্বাস করো।"
TypeScript নিজে type বুঝতে না পারলে আমরা manually বলে দিতে পারি `as` keyword দিয়ে।

### Use Case

DOM থেকে element নেওয়ার সময় TypeScript জানে না এটা কোন ধরনের element। তখন আমরা বলে দিই।

### Example

```typescript
// TypeScript মনে করে এটা HTMLElement
const input = document.getElementById("username");

// কিন্তু আমরা জানি এটা HTMLInputElement
// তাই assert করলাম
const input2 = document.getElementById("username") as HTMLInputElement;
input2.value = "Rahim"; // ✅ এখন .value access করা যাবে

// আরেকটি উদাহরণ
let data: unknown = "Hello TypeScript";

// unknown থেকে string হিসেবে ব্যবহার করতে হলে
const length = (data as string).length;
console.log(length); // 16

// দুটো syntax আছে — দুটোই একই কাজ করে
const name1 = data as string;       // Modern syntax (recommended)
const name2 = <string>data;         // পুরনো syntax (JSX-এ কাজ করে না)
```

---

## 2-2 Type Interface

### এটা কী?

**Interface** হলো object-এর structure বা blueprint বলে দেওয়ার উপায়।
`type alias`-এর মতোই কাজ করে, কিন্তু interface-এ **extend** করা যায় এবং বারবার declare করলে merge হয়।

### Use Case

একটি `User` object-এ কী কী থাকবে সেটা আগে থেকে define করে রাখা।

### Example

```typescript
// Interface define করা
interface User {
  id: number;
  name: string;
  email: string;
}

// Interface ব্যবহার করা
const user: User = {
  id: 1,
  name: "Rahim",
  email: "rahim@gmail.com",
};

// Interface extend করা — পুরনো interface-এর সব নিয়ে নতুন কিছু যোগ
interface Admin extends User {
  role: "admin" | "superadmin";
  permissions: string[];
}

const admin: Admin = {
  id: 2,
  name: "Karim",
  email: "karim@gmail.com",
  role: "admin",
  permissions: ["read", "write", "delete"],
};

// Interface merge — একই নামে দুবার লিখলে merge হয়
interface Product {
  name: string;
}
interface Product {
  price: number;
}
// এখন Product-এ name এবং price দুটোই আছে
const p: Product = { name: "Laptop", price: 50000 }; // ✅

// Type alias-এ এটা করলে error হয়
```

---

## 2-3 Generics in TypeScript

### এটা কী?

**Generics** হলো এমন একটি feature যেটা দিয়ে flexible এবং reusable code লেখা যায়।
type আগে থেকে fix না করে, ব্যবহারের সময় বলে দেওয়া যায়।

`<T>` হলো type parameter — এটা যেকোনো নাম হতে পারে, কিন্তু `T` convention।

### Use Case

একটি function যেটা number-এর array-ও নিতে পারবে, string-এর array-ও নিতে পারবে — আলাদা আলাদা function না লিখে।

### Example

```typescript
// Generics ছাড়া — আলাদা আলাদা function লিখতে হচ্ছে
function getFirstNumber(arr: number[]): number {
  return arr[0];
}
function getFirstString(arr: string[]): string {
  return arr[0];
}

// Generics দিয়ে — একটি function-ই সব কাজ করবে
function getFirst<T>(arr: T[]): T {
  return arr[0];
}

getFirst<number>([1, 2, 3]);         // 1
getFirst<string>(["a", "b", "c"]);   // "a"
getFirst<boolean>([true, false]);     // true

// TypeScript নিজেও type বুঝে নিতে পারে
getFirst([10, 20, 30]);  // ✅ TypeScript বুঝবে এটা number

// Generic দিয়ে wrapper object
function wrapValue<T>(value: T): { data: T } {
  return { data: value };
}

const wrapped = wrapValue("Hello");
console.log(wrapped.data); // "Hello"
```

---

## 2-4 Generics with Interface

### এটা কী?

Interface-এর মধ্যে Generic ব্যবহার করা যায়। এতে interface flexible হয় —
একই interface দিয়ে ভিন্ন ভিন্ন type-এর data handle করা যায়।

### Use Case

API response সবসময় একই structure-এ আসে কিন্তু `data` field-এ ভিন্ন ভিন্ন জিনিস থাকে।

### Example

```typescript
// Generic Interface — API response-এর জন্য
interface ApiResponse<T> {
  success: boolean;
  message: string;
  data: T;
}

// User data-র জন্য ব্যবহার
interface User {
  id: number;
  name: string;
}

const userResponse: ApiResponse<User> = {
  success: true,
  message: "User found",
  data: {
    id: 1,
    name: "Rahim",
  },
};

// Product list-এর জন্য একই interface
interface Product {
  name: string;
  price: number;
}

const productResponse: ApiResponse<Product[]> = {
  success: true,
  message: "Products found",
  data: [
    { name: "Laptop", price: 50000 },
    { name: "Phone", price: 20000 },
  ],
};

// Generic Interface — Box এর উদাহরণ
interface Box<T> {
  value: T;
  label: string;
}

const numberBox: Box<number> = { value: 42, label: "Age" };
const stringBox: Box<string> = { value: "Dhaka", label: "City" };
```

---

## 2-5 Generics with Function

### এটা কী?

Function-এ Generic ব্যবহার করলে একই function দিয়ে বিভিন্ন type-এর data process করা যায়।
Multiple type parameter-ও ব্যবহার করা যায়।

### Use Case

দুটি ভিন্ন type-এর value একসাথে নিয়ে pair বানানো, অথবা array filter করা।

### Example

```typescript
// দুটি Generic parameter
function makePair<T, U>(first: T, second: U): [T, U] {
  return [first, second];
}

makePair<string, number>("Age", 25);    // ["Age", 25]
makePair<number, boolean>(1, true);     // [1, true]
makePair("Name", "Rahim");             // ["Name", "Rahim"]

// Generic function — array থেকে unique values বের করা
function removeDuplicates<T>(arr: T[]): T[] {
  return [...new Set(arr)];
}

removeDuplicates<number>([1, 2, 2, 3, 3, 4]); // [1, 2, 3, 4]
removeDuplicates<string>(["a", "b", "a", "c"]); // ["a", "b", "c"]

// Generic দিয়ে identity function
function identity<T>(arg: T): T {
  return arg;
}

// Generic দিয়ে merge করা
function merge<T, U>(obj1: T, obj2: U): T & U {
  return { ...obj1, ...obj2 } as T & U;
}

const result = merge({ name: "Rahim" }, { age: 25 });
console.log(result); // { name: "Rahim", age: 25 }
```

---

## 2-6 Constraint in TypeScript

### এটা কী?

**Constraint** মানে Generic-এ যেকোনো type না নিয়ে, শুধু নির্দিষ্ট ধরনের type নেওয়া।
`extends` keyword দিয়ে constraint দেওয়া হয়।

### Use Case

এমন একটি function যেটা শুধু object নেবে, primitive type নেবে না। অথবা শুধু সেই type নেবে যেটায় `length` property আছে।

### Example

```typescript
// Constraint ছাড়া সমস্যা
function getLength<T>(arg: T): number {
  return arg.length; // ❌ Error: T-তে length নাও থাকতে পারে
}

// Constraint দিয়ে সমাধান
// T অবশ্যই length property সহ হতে হবে
function getLength2<T extends { length: number }>(arg: T): number {
  return arg.length; // ✅
}

getLength2("Hello");        // 5 ✅ string-এ length আছে
getLength2([1, 2, 3]);      // 3 ✅ array-তে length আছে
getLength2(42);             // ❌ Error: number-এ length নেই

// Object constraint
function getProperty<T extends object>(obj: T): T {
  return obj;
}

getProperty({ name: "Rahim" }); // ✅
getProperty("string");          // ❌ Error

// Specific interface দিয়ে constraint
interface HasName {
  name: string;
}

function greet<T extends HasName>(person: T): string {
  return "Hello, " + person.name;
}

greet({ name: "Karim", age: 25 }); // ✅ name আছে
greet({ age: 25 });                // ❌ Error: name নেই
```

---

## 2-7 keyOf Constraint with Generics

### এটা কী?

**`keyof`** operator কোনো object-এর সব key-এর union type বানায়।
Generic-এর সাথে ব্যবহার করলে object-এর নির্দিষ্ট key-এই access সীমাবদ্ধ রাখা যায়।

### Use Case

কোনো object থেকে যেকোনো property-র value বের করার function যেটা ভুল key দিলে error দেবে।

### Example

```typescript
// keyof দিয়ে type বানানো
interface User {
  id: number;
  name: string;
  email: string;
}

type UserKeys = keyof User;
// UserKeys = "id" | "name" | "email"

let key: UserKeys = "name";  // ✅
key = "phone";               // ❌ Error: "phone" নেই

// keyof Constraint with Generics
// K অবশ্যই T-এর একটি key হতে হবে
function getValue<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { id: 1, name: "Rahim", email: "rahim@gmail.com" };

getValue(user, "name");   // "Rahim" ✅
getValue(user, "id");     // 1 ✅
getValue(user, "phone");  // ❌ Error: "phone" user-এ নেই

// Practical example — object update করা
function updateField<T, K extends keyof T>(
  obj: T,
  key: K,
  value: T[K]
): T {
  return { ...obj, [key]: value };
}

const updated = updateField(user, "name", "Karim"); // ✅
const wrong = updateField(user, "name", 123);        // ❌ Error: name-এ number দেওয়া যাবে না
```

---

## 2-8 Explore Enum

### এটা কী?

**Enum** হলো related constant-এর একটি group।
কিছু নির্দিষ্ট value-এর মধ্যে কোনটা ব্যবহার করা হচ্ছে সেটা readable করে তোলে।

### Use Case

Order-এর status (Pending, Processing, Delivered), দিকনির্দেশনা (Up, Down, Left, Right) — এই ধরনের fixed value গুলোর জন্য।

### Example

```typescript
// Numeric Enum — default 0 থেকে শুরু হয়
enum Direction {
  Up,     // 0
  Down,   // 1
  Left,   // 2
  Right,  // 3
}

let move: Direction = Direction.Up;
console.log(move);          // 0
console.log(Direction.Left); // 2

// Custom number দেওয়া যায়
enum StatusCode {
  OK = 200,
  NotFound = 404,
  ServerError = 500,
}

console.log(StatusCode.OK);       // 200
console.log(StatusCode.NotFound); // 404

// String Enum — value string হয়
enum OrderStatus {
  Pending = "PENDING",
  Processing = "PROCESSING",
  Shipped = "SHIPPED",
  Delivered = "DELIVERED",
}

let status: OrderStatus = OrderStatus.Pending;
console.log(status); // "PENDING"

// Function-এ enum ব্যবহার
function processOrder(status: OrderStatus): string {
  if (status === OrderStatus.Delivered) {
    return "Order complete!";
  }
  return "Order in progress...";
}

processOrder(OrderStatus.Delivered); // "Order complete!"
```

---

## 2-9 Use `as const` instead of Enum

### এটা কী?

Enum-এর বিকল্প হিসেবে `as const` ব্যবহার করা যায়।
`as const` দিলে object-এর সব value **readonly** হয়ে যায় এবং TypeScript সঠিক literal type ধরে।

Enum-এর চেয়ে `as const` অনেকে পছন্দ করে কারণ এটা plain JavaScript object — extra complexity নেই।

### Use Case

Enum-এর মতো fixed value রাখতে চাই কিন্তু simpler syntax চাই।

### Example

```typescript
// Enum দিয়ে
enum Direction {
  Up = "UP",
  Down = "DOWN",
}

// as const দিয়ে একই কাজ
const Direction = {
  Up: "UP",
  Down: "DOWN",
} as const;

// as const ছাড়া TypeScript মনে করে value পরিবর্তন হতে পারে
const Sizes = {
  Small: "small",
  Medium: "medium",
  Large: "large",
};
// Sizes.Small এর type: string (সঠিক না)

// as const দিলে
const Sizes2 = {
  Small: "small",
  Medium: "medium",
  Large: "large",
} as const;
// Sizes2.Small এর type: "small" (exact literal type)

// Type বের করা
type SizeType = typeof Sizes2[keyof typeof Sizes2];
// "small" | "medium" | "large"

function setSize(size: SizeType): void {
  console.log(size);
}

setSize("small");  // ✅
setSize("xl");     // ❌ Error

// as const — array-তেও কাজ করে
const ROLES = ["admin", "user", "moderator"] as const;
type Role = typeof ROLES[number];
// "admin" | "user" | "moderator"
```

---

## 2-10 Explore Conditional Type

### এটা কী?

**Conditional Type** মানে condition-এর উপর নির্ভর করে type ঠিক হওয়া।
Syntax দেখতে ternary operator-এর মতো: `T extends U ? X : Y`

"যদি T, U-এর মতো হয় তাহলে type হবে X, না হলে Y।"

### Use Case

Input type-এর উপর ভিত্তি করে return type আলাদা হবে এমন situation।

### Example

```typescript
// Basic Conditional Type
type IsString<T> = T extends string ? "yes" : "no";

type A = IsString<string>;  // "yes"
type B = IsString<number>;  // "no"
type C = IsString<boolean>; // "no"

// Practical উদাহরণ — Array হলে element type বের করো
type Flatten<T> = T extends Array<infer U> ? U : T;

type Str = Flatten<string[]>;   // string
type Num = Flatten<number[]>;   // number
type Bool = Flatten<boolean>;   // boolean (array না, তাই নিজেই)

// NonNullable — null এবং undefined বাদ দেওয়া
type NonNullable<T> = T extends null | undefined ? never : T;

type Clean = NonNullable<string | null | undefined>;
// string

// Conditional type with union
type ToArray<T> = T extends any ? T[] : never;

type StrOrNumArray = ToArray<string | number>;
// string[] | number[]
```

---

## 2-11 Explore Mapped Types

### এটা কী?

**Mapped Type** মানে একটি existing type-এর সব property ঘুরে ঘুরে নতুন type বানানো।
`{ [K in keyof T]: ... }` syntax ব্যবহার করা হয়।

### Use Case

কোনো object-এর সব property optional বা readonly বানানো, অথবা সব property-র type পরিবর্তন করা।

### Example

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

// সব property Optional বানানো (TypeScript-এর Partial এভাবেই কাজ করে)
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};

type PartialUser = MyPartial<User>;
// { id?: number; name?: string; email?: string }

// সব property Readonly বানানো
type MyReadonly<T> = {
  readonly [K in keyof T]: T[K];
};

type ReadonlyUser = MyReadonly<User>;
const u: ReadonlyUser = { id: 1, name: "Rahim", email: "r@r.com" };
u.name = "Karim"; // ❌ Error: readonly

// সব property-র type boolean বানানো
type Flags<T> = {
  [K in keyof T]: boolean;
};

type UserFlags = Flags<User>;
// { id: boolean; name: boolean; email: boolean }

// Practical — form validation state
const validationState: UserFlags = {
  id: true,
  name: false,   // নাম invalid
  email: true,
};
```

---

## 2-12 Explore Utility Types

### এটা কী?

TypeScript-এ কিছু built-in utility type আছে যেগুলো দিয়ে existing type থেকে নতুন type সহজে বানানো যায়।
এগুলো আলাদাভাবে লেখার দরকার নেই — TypeScript-এই দেওয়া আছে।

### Use Case

Update করার সময় সব field optional লাগে, কিন্তু Create করার সময় সব required — এই সমস্যা utility type দিয়ে সমাধান।

### Example

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  role: "admin" | "user";
}

// Partial<T> — সব property optional করে
type UpdateUser = Partial<User>;
// { id?: number; name?: string; email?: string; ... }

const update: UpdateUser = { name: "Karim" }; // ✅ বাকিগুলো না দিলেও চলে

// Required<T> — সব property required করে
type StrictUser = Required<User>;
// সব property দিতেই হবে

// Readonly<T> — সব property readonly করে
type FrozenUser = Readonly<User>;
const frozen: FrozenUser = { id: 1, name: "Rahim", email: "r@r.com", password: "1234", role: "user" };
frozen.name = "Karim"; // ❌ Error: readonly

// Pick<T, K> — নির্দিষ্ট property নেওয়া
type LoginForm = Pick<User, "email" | "password">;
// { email: string; password: string }

// Omit<T, K> — নির্দিষ্ট property বাদ দেওয়া
type PublicUser = Omit<User, "password">;
// { id, name, email, role }

// Record<K, V> — key-value mapping বানানো
type UserMap = Record<string, User>;
const users: UserMap = {
  "u1": { id: 1, name: "Rahim", email: "r@r.com", password: "1234", role: "user" },
  "u2": { id: 2, name: "Karim", email: "k@k.com", password: "5678", role: "admin" },
};

// Exclude<T, U> — union থেকে কিছু বাদ দেওয়া
type OnlyStrOrNum = Exclude<string | number | boolean, boolean>;
// string | number

// ReturnType<T> — function-এর return type বের করা
function getUser() {
  return { id: 1, name: "Rahim" };
}
type UserReturnType = ReturnType<typeof getUser>;
// { id: number; name: string }
```

---

## সব topic এক নজরে

| Topic | Keyword / Syntax | কাজ |
|---|---|---|
| Type Assertion | `as Type` | TypeScript-কে type বলে দেওয়া |
| Interface | `interface` | Object-এর blueprint |
| Generics | `<T>` | Flexible reusable type |
| Generics + Interface | `interface Box<T>` | Interface-এ generic |
| Generics + Function | `function fn<T, U>` | Function-এ multiple generic |
| Constraint | `T extends SomeType` | Generic-এর সীমা বেঁধে দেওয়া |
| keyOf Constraint | `K extends keyof T` | শুধু valid key নেওয়া |
| Enum | `enum Status {}` | Fixed constant-এর group |
| as const | `{} as const` | Readonly literal object |
| Conditional Type | `T extends U ? X : Y` | Condition-এ type ঠিক করা |
| Mapped Type | `[K in keyof T]` | সব property loop করে নতুন type |
| Utility Types | `Partial`, `Omit`, `Pick`... | Built-in helper types |