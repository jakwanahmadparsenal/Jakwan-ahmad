যাকওয়ান আহমদ — প্রথম ওয়েব সংস্করণ

এই ফোল্ডারের index.html হলো প্রথম লগইন-সহ ড্যাশবোর্ড।
অনুমোদিত Gmail: ahmadjakwan25@gmail.com

গুরুত্বপূর্ণ:
- Firebase config-এ থাকা apiKey ও appId ওয়েব অ্যাপের public config।
- এই প্রথম সংস্করণে শুধু Google sign-in ও UI-তে email allowlist আছে।
- বাস্তব ব্যক্তিগত তথ্য/হিসাব সংরক্ষণ চালুর আগে Firestore Database ও কঠোর Security Rules সেট করতে হবে।
- Google Authentication-এর Authorized domains-এ প্রকাশিত সাইটের domain যোগ করতে হবে।
- Firebase Hosting deploy করতে Firebase CLI লাগবে; GitHub ছাড়াই Netlify-তে এই ফোল্ডার আপলোড করা যায়, তবে domain অনুমোদন করতে হবে।

প্রকাশের আগে Firebase Console > Authentication > Settings > Authorized domains-এ Netlify domain যোগ করুন।
