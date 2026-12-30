# Hi, I'm Ahmad AL Saffan 👋

**Android Developer | Software Testing** | Gomel, Belarus

I build Android apps in Arabic and English, then try to break them. I am a final-year software engineering student, looking for an internship or traineeship in **Android development** or **software testing (QA)**.

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=netlify&logoColor=white)](https://ahmadalsaffan.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmad-alsaffan-647341270)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ahmadalsaffan9@gmail.com)

---

## About me

- 🎓 Software Engineering at Francisk Skorina Gomel State University, graduating in June 2027
- 📱 I take an app from the idea to design, development and testing
- 🔎 I test my own apps by hand, with unusual cases, on different phones, and in both languages
- 🤖 I use [Claude Code](https://claude.com/claude-code) throughout development, from planning features to writing and debugging code
- 📚 Learning now: testing theory, test cases, bug reports, and unit testing with JUnit

---

## Bugs I found in my own apps

| App | What I did | What went wrong | What I changed |
|---|---|---|---|
| **BANK AL-DEIR** | Sent money to my own wallet | The balance went up | The app now refuses a transfer to your own account |
| **Decivio** | Shared a second product link | It deleted the first link, so there was nothing to compare | The app now accepts more than one link |
| **Decivio** | Shared a link from a store that blocks reading | The result was incomplete, with no warning | The app now says that the store is not supported |
| **Paxri** | Asked the AI coach for the top 10 football players | It answered, although it is a fitness coach | It now refuses questions outside fitness |
| **Paxri** | Mixed Arabic and English in one line | The words appeared in the wrong order | The order is now correct |
| **Paxri** | Tried the app on a phone with an older Android version | The keyboard did not open | The keyboard now opens |

---

## Skills

**Languages:** Kotlin, Java, SQL  
**Android:** XML layouts, Material Design, MVVM, ViewModel, repository pattern  
**Backend:** Firebase, Supabase, REST APIs  
**Testing:** manual testing, edge cases, AI answers, Arabic and English interfaces  
**Tools:** Git, GitHub, Android Studio, Figma, Claude Code

---

## Projects

### 🌸 [Paxri](https://paxri.flashdevhub.com)
<a href="https://paxri.flashdevhub.com"><img src="https://raw.githubusercontent.com/AhmadALSaffan/AhmadALSaffan/main/media/paxri.webp" alt="Paxri film: the logo's petals come together, then phones show the calories left today, the AI coach, an illustrated workout and the app in English and Arabic" width="100%" /></a>

A nutrition and workout tracker in Arabic and English, with an AI coach that writes meal and training plans.

- Log food by search, photo or barcode, and see what is left for the day
- Follow illustrated exercises, and track steps, walks and weight

**Built with:** Kotlin, Jetpack Compose, Firebase  
**Status:** finished, not yet on Google Play. Private code.  
**[Website](https://paxri.flashdevhub.com)** • **[Film with sound](https://github.com/AhmadALSaffan/AhmadALSaffan/blob/main/media/paxri-film.mp4)**

---

### ⚖️ [Decivio](https://decivio.flashdevhub.com)

An AI decision assistant. It compares your options by what matters to you, and explains its recommendation.

**Built with:** Kotlin, Jetpack Compose, Firebase  
**Status:** not yet on Google Play. Private code.  
**[Website](https://decivio.flashdevhub.com)**

---

### 🏦 [BANK AL-DEIR](https://github.com/AhmadALSaffan/BANK-AL-DEIR)

A demo banking app, made for learning. It is not a real bank.

- Sign-up, PIN login, bank cards and transaction history
- Transfers between wallets, and payments by QR code

**Built with:** Kotlin, XML layouts, Firebase Auth, Realtime Database

---

### ✈️ [Skypass](https://github.com/AhmadALSaffan/skypass)
<a href="https://github.com/AhmadALSaffan/AhmadALSaffan/blob/main/media/skypass-film.mp4"><img src="https://raw.githubusercontent.com/AhmadALSaffan/AhmadALSaffan/main/media/skypass.webp" alt="Skypass film: a split-flap board spells the name, a phone on a taxiway shows the sliding bottom bar, a payment slides through, a boarding pass lifts off the screen, and Explore, Hotels and Car rental stand side by side" width="100%" /></a>

A travel app with a look borrowed from airport signs. Search flights, choose a seat, pay, and get a boarding pass, then book a hotel and a car. I planned the features and the design, and used Claude Code to write the code.

**Built with:** Kotlin, Jetpack Compose, Supabase  
**[Film with sound](https://github.com/AhmadALSaffan/AhmadALSaffan/blob/main/media/skypass-film.mp4)**

---

### 🎬 [Neon Noir](https://github.com/AhmadALSaffan/Neon-Nior)
<a href="https://github.com/AhmadALSaffan/AhmadALSaffan/blob/main/media/neon-noir-film.mp4"><img src="https://raw.githubusercontent.com/AhmadALSaffan/AhmadALSaffan/main/media/neon-noir.webp" alt="Neon Noir film: a phone among cinema tickets and popcorn finds a film by mood, lights the wall with each poster, saves one to the watchlist, and a neon N flickers on" width="100%" /></a>

Helps you decide what to watch tonight. Describe a mood in Arabic or English, and it suggests films with a reason for each one.

**Built with:** Kotlin, XML layouts, Firebase Auth, OMDb API  
**[Download the APK](https://github.com/AhmadALSaffan/Neon-Nior/releases/latest)** • **[Film with sound](https://github.com/AhmadALSaffan/AhmadALSaffan/blob/main/media/neon-noir-film.mp4)**

---

### 🤖 [Rafiq — رفيق](https://github.com/AhmadALSaffan/RAFIQ)
<img width="100%"  alt="v24-terminal-en" src="https://github.com/user-attachments/assets/9a70e856-d62f-43cd-8355-e39eaf35beaa" />

An Arabic-first, right-to-left AI agent for Windows. Connect the model you already use and Rafiq gets real tools on your machine: it works with your files and commands, designs interfaces with a live preview, connects to your services through MCP, and now **makes motion-graphics videos from a conversation**.

**Built with:** Tauri, React, Python

- Bring your own model: Anthropic, OpenAI, Gemini, DeepSeek, GitHub Copilot, or a local Ollama model
- **Rafiq Motion:** describe a video and the model builds it — Arabic text, shapes, 46,000+ icons, your clips, voice-over and music
- A real video editor: layers, timeline, full preview, brand kits, offline voice and captions
- Export to MP4 (up to 4K 60 fps on the GPU) or Lottie, checked frame by frame against the editor
- 50+ ready-made MCP servers (GitHub, Figma, Notion, Linear, Vercel…) with one-click browser sign-in
- Tasks, schedules, a design studio and per-workspace budgets — and nothing sensitive happens without your approval

---

### 💬 [WA Chat Viewer](https://wachatviewer-app.netlify.app)
<a href="https://wachatviewer-app.netlify.app"><img src="https://raw.githubusercontent.com/AhmadALSaffan/AhmadALSaffan/main/media/wa-chat-viewer.webp" alt="WA Chat Viewer film: an old chat opened again on a phone, with its photos, voice notes, bubble colours and statistics" width="100%" /></a>

An Android app that opens chats exported from WhatsApp and shows them as a chat again, with photos, stickers and voice notes in place. It works fully offline: the app has no internet permission, so chats stay on the phone.

**[Visit the website](https://wachatviewer-app.netlify.app)** • **[Watch the film with sound](https://wachatviewer-app.netlify.app/film.mp4)** • Coming to Google Play • 🔒 Private source code

**Built with:** Kotlin, XML layouts

- Reads Android and iPhone exports, including Arabic ones, plus Telegram, Instagram and Messenger exports
- Search inside chats and the text in photos, and a calendar of every day you talked
- Relive a chat as a story, a message-by-message replay or a photo slideshow with music
- Custom bubble colours, backgrounds and fonts, and statistics for every chat
- App lock, hidden chats and password-encrypted backups
- English and Arabic, light and dark themes, and a two-page layout on tablets

---

### 🛠️ [Yalla Khedma](https://github.com/AhmadALSaffan/Yalla-Khidma)
<img width="100%" height="600" src="https://raw.githubusercontent.com/AhmadALSaffan/Yalla-Khidma/security/server-side-otp-and-auth-hardening/docs/media/yalla-khedma-demo-hd.gif" alt="Yalla Khedma demo">

A bilingual Arabic-first services marketplace connecting clients with verified providers (plumbers, electricians, tutors, cleaners…) — built with Kotlin Multiplatform for Android & iOS, fully RTL.

**Built with:** Kotlin Multiplatform, Compose Multiplatform, Firebase

- Google & email sign-in with ID verification flow for providers
- Browse categories, providers, and services with live Firestore snapshots
- Booking with price negotiation, saved payment cards (AES-256-GCM encrypted), and coupon redemption
- Provider dashboard with booking management, service listing, and OTP-gated profile edits

---

### 🌍 [East Syria](https://github.com/AhmadALSaffan/East-Syria)
<img width="100%" height="600" alt="video-erasio (1)" src="https://raw.githubusercontent.com/AhmadALSaffan/East-Syria/master/app/eastsyria.gif" />

A community-focused informational app providing real-time updates about the East Syria region.

**Built with:** Kotlin, Firebase

- Real-time data synchronization
- Custom UI layouts with elegant design
- Cloud-based content management

---

## Languages

**Arabic:** native | **English:** C1 Advanced (EF SET 62/100) | **Russian:** beginner

---

## Contact

I am open to internships and traineeships in Android development and QA.

📧 ahmadalsaffan9@gmail.com | 💼 [LinkedIn](https://www.linkedin.com/in/ahmad-alsaffan-647341270)
