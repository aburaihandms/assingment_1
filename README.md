Topic 1: Interfaces এবং Types এর মধ্যে পার্থক্য

TypeScript-এ  interface এবং type—দুটোই অবজেক্টের স্ট্রাকচার বা আকার বর্ণনা করতে ব্যবহৃত হয়। তবে এদের মধ্যে কিছু উল্লেখযোগ্য পার্থক্য রয়েছে।

১। Declaration Merging

interface একাধিকবার উল্লেখ করলে তারা এক সঙ্গে হয়ে যায়।
কিন্তু  type এক সঙ্গে হয় না।

যেমন নিম্নে কিছু উদাহরণ দেয়া হলোঃ

interface User {
  name: string;
}

interface User {
  age: number;
}

const person: User = {
  name: "Raihan",
  age: 25,
};


এখানে দুটি interface User একসঙ্গে হয়েছে।

👉 Types এ এটি করা যায় না।

২. টাইপ কম্বিনেশন

type দিয়ে union এবং intersection তৈরি করা যায়, তবে interface দিয়ে union করা যায় না।
যেমনঃ type Status = "success" | "error"; // union type

৩. Primitive টাইপ সংজ্ঞায়ন
type ব্যবহার করে আমরা primitive টাইপ এর alias তৈরি করা যায়, কিন্তু interface দিয়ে  alias তৈরি করা যায়না ।

যেমনঃ type ID = string | number;

৪. class এর সাথে ব্যবহার
interface সাধারণত class-এর জন্য contract তৈরি করতে বেশি উপযোগী।

Topic 2: any, unknown এবং never এর পার্থক্য

TypeScript-এ তিনটি special টাইপ আছে—any, unknown, এবং never।
প্রতিটি আলাদা উদ্দেশ্যে ব্যবহৃত হয়।

 ১. "any" টাইপ


সহজ কথায়, any টাইপ ব্যবহার করলে TypeScript-এর টাইপ চেকিং বন্ধ হয়ে যায়। এর ফলে ওই নির্দিষ্ট ভেরিয়েবলের ক্ষেত্রে TypeScript সাধারণ JavaScript-এর মতো আচরণ করে, যেখানে টাইপের উপর কোনো কঠোরতা থাকে না। 
let value: any = "Hello";
value = 10;
value = true;

TypeScript Warning থেকে বাঁচাবে না — ভুল করলেও error দেবে না।

২. unknown টাইপ
unknown হলো safer version of any।
আপনি কোনো variable-কে unknown দিলে, তার উপর অপারেশন করার আগে TypeScript আপনাকে টাইপ চেক করতে বাধ্য করবে।

let data: unknown = "Hello";
if (typeof data === "string") {
  console.log(data.toUpperCase());
}

এখানে type guard ছাড়া data.toUpperCase() চালানো যাবে না।

৩. never টাইপ
never সেই সব ফাংশন বা ভ্যালু বোঝায় যেগুলো কখনো return করে না।
যেমন: Error throw করে এমন ফাংশন
function throwError(msg: string): never {
  throw new Error(msg);
}

অন্য দিকে: Infinite loop
function loopForever(): never {
  while (true) {}
}
never মানে হলো—কিছুই return হবে না এবং execution শেষ হবে না।



