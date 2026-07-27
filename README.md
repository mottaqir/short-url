# Personal URL Shortener

## নতুন লিংক অ্যাড করবে কীভাবে

1. `links.json` ফাইল খুলো (GitHub এ সরাসরি এডিট করা যায়, pencil icon চাপো)
2. এভাবে নতুন লাইন যোগ করো:

```json
{
  "example": "https://www.google.com",
  "icu": "https://mottaqir.github.io/iCU-Calc",
  "paper": "https://example.com/tomar-lomba-url-eikhane"
}
```

⚠️ খেয়াল রাখবে: শেষ লাইন ছাড়া প্রতিটা লাইনের শেষে কমা `,` থাকতে হবে।

3. নিচে "Commit changes" চাপো
4. ১-২ মিনিট পর তোমার শর্ট লিংক লাইভ হয়ে যাবে

## তোমার শর্ট লিংক ব্যবহার হবে এভাবে

```
https://mottaqir.github.io/short/?to=paper
```

(যদি কাস্টম ডোমেইন সেট করো, তাহলে আরও ছোট হবে, যেমন `short.mottaqir.com/paper`)
