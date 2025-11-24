Blog Post 1 : What are some differences between interfaces and types in TypeScript?

JavaScript-এ আমরা সাধারণত data structure বা object-এর কাঠামো সম্পর্কে কোনও নিশ্চয়তা পাই না। এই সমস্যা দূর করতে এসেছে TypeScript, যা কোডকে আরও নিরাপদ, নির্ভুল, predictable করে তোলে। 
TypeScript শেখার শুরুতেই আমরা দুটি গুরুত্বপূর্ণ বিষয় দেখতে পাই 
interface এবং type।এগুলো দেখতে প্রায় একইরকম হলেও আচরণ ও ব্যবহারের দিক থেকে বেশ কিছু পার্থক্য রয়েছে।

Interface কী?
TypeScript-এ interface হলো একটি নীলনকশা (Blueprint), যা বলে দেয়—
“একটি অবজেক্ট কী কী প্রপার্টি ধারণ করবে এবং সেগুলোর টাইপ কী হবে।”
অর্থাৎ interface মূলত object-এর shape নির্ধারণ করে।

উদাহরণ: 
interface User {
  name: string;
  age: number;
}

এখানে আমরা TypeScript-কে জানাচ্ছি যে,
যে ভ্যারিয়েবলকে User টাইপ বলা হবে, তার অবশ্যই name এবং age থাকতে হবে।
Interface সাধারণত object modeling, data design, class structure ইত্যাদির ক্ষেত্রে বেশি ব্যবহৃত হয়।


Type alias কী?
TypeScript-এর type alias হলো একটি বহুমুখী (versatile) টাইপ সিস্টেম, যা দিয়ে  অবজেক্ট শেপ ,ফাংশন টাইপ,টিউপল,ইউনিয়ন,ইন্টারসেকশন ,প্রিমিটিভ টাইপের নাম ,সবকিছু define করতে পারো!

উদাহরণ:
type ID = number | string;
type Point = { x: number; y: number };
Type alias interface-এর তুলনায় বেশি flexible, কারণ এটি শুধু object নয়, যেকোনো ধরনের type represent করতে পারে।



| বিষয়                                | Interface                                            | Type                                                              |                                        |
| ----------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------- | -------------------------------------- |
| **মূল ব্যবহার**                     | Object shape define করতে                             | Object + Primitive + Union + Tuple সবকিছু define করতে পারে        |                                        |
| **Declaration merging**             | **হ্যাঁ** — একই নামে একাধিক interface লিখলে merge হয় | **না** — type একবার declare করলে আবার একই নামে declare করা যায় না |                                        |
| **Extends (Inheritance)**           | সহজে extend করা যায়: `interface A extends B {}`      | extend করা যায়, তবে syntax একটু complex: `type A = B & {}`        |                                        |
| **Implement (Class এর সাথে)**       | Class সহজে implement করতে পারে                       | Class implement করতে পারে, কিন্তু interface বেশি standard         |                                        |
| **Union / Intersection support**    | Union তৈরি করা যায় না                                | ✔ Union (`                                                        | `) এবং Intersection (`&`) তৈরি করা যায় |
| **Primitive type define করা**       | নেই                                                  | ✔ প্রিমিটিভ define করা যায় যেমন: `type ID = string                | number`                                |
| **Mapped types তৈরি করা**           | সীমিত                                                | ✔ শক্তিশালী support (Record, Partial, Readonly etc.)              |                                        |
| **Function signature লেখার সুবিধা** | করা যায় কিন্তু syntax একটু বড়                        | ✔ Function type define করা আরও clean                              |                                        |
| **React এ ব্যবহার**                 | Object props structure define করতে খুব জনপ্রিয়       | Complex props / utility types এর জন্য বেশি ব্যবহৃত                |                                        |



