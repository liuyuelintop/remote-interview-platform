# Remote Interview Platform

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen?logo=vercel)](https://remote-interview-platform-three.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Repo-blue?logo=github)](https://github.com/liuyuelintop/remote-interview-platform)

A modern, full-stack remote interview platform for seamless technical interviews, collaborative coding, and real-time feedback.  
**Try it now:** [remote-interview-platform-three.vercel.app](https://remote-interview-platform-three.vercel.app/)

---

## ✨ Features

- **Live Video Calls:** High-quality, real-time interviews powered by Stream Video SDK.
- **Interview Scheduling:** Schedule, manage, and join interviews with ease.
- **Collaborative Code Editor:** Real-time code collaboration with syntax highlighting for JavaScript, Python, and Java.
- **Recording & Playback:** Record interviews and review past sessions.
- **Feedback & Comments:** Leave ratings and comments after interviews.
- **Authentication:** Secure login and user management with Clerk.
- **Responsive UI:** Beautiful, accessible design with Tailwind CSS and Geist font.
- **Role Management:** Distinct roles for candidates and interviewers.
- **Convex Backend:** Real-time data, scalable functions, and persistent storage.

---

## 🚀 Demo

> **Live Demo:**  
> [remote-interview-platform-three.vercel.app](https://remote-interview-platform-three.vercel.app/)

> **Watch the full build on YouTube:**  
> [![YouTube Video](https://img.shields.io/badge/Watch%20on-YouTube-red?logo=youtube)](https://www.youtube.com/watch?v=ZuwigEmwsTM)

---

## 🛠️ Tech Stack

- **Frontend:** [Next.js](https://nextjs.org/), [TypeScript](https://www.typescriptlang.org/), [Tailwind CSS](https://tailwindcss.com/)
- **Backend:** [Convex](https://convex.dev/) (serverless functions & database)
- **Video:** [Stream Video SDK](https://getstream.io/video/)
- **Auth:** [Clerk](https://clerk.dev/)
- **UI:** [Geist Font](https://vercel.com/font), [Lucide Icons](https://lucide.dev/)

---

## 📦 Getting Started

1. **Clone the repo:**
   ```bash
   git clone https://github.com/liuyuelintop/remote-interview-platform.git
   cd remote-interview-platform
   ```

2. **Install dependencies:**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables:**

   Create a `.env.local` file and add your keys:
   ```
   NEXT_PUBLIC_STREAM_API_KEY=your_stream_api_key
   STREAM_SECRET_KEY=your_stream_secret
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   CLERK_SECRET_KEY=your_clerk_secret_key
   NEXT_PUBLIC_CONVEX_URL=your_convex_url
   ```

4. **Run the development server:**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   # or
   bun dev
   ```

5. **Open [http://localhost:3000](http://localhost:3000) in your browser.**

---

## 📚 Project Structure

```
├── src/
│   ├── app/                # Next.js app directory
│   ├── components/         # UI components (CodeEditor, MeetingRoom, etc.)
│   ├── hooks/              # Custom React hooks
│   ├── constants/          # Shared constants (questions, languages, etc.)
│   ├── lib/                # Utility functions
│   └── actions/            # Server actions (Stream, etc.)
├── convex/                 # Convex backend functions
├── public/                 # Static assets (images, icons)
├── README.md
├── package.json
└── ...
```

---

## 🧑‍💻 Contributing

Contributions, issues, and feature requests are welcome!  
Feel free to [open an issue](https://github.com/liuyuelintop/remote-interview-platform/issues) or submit a pull request.

---

## ⭐️ Star This Project

If you find this project useful, please consider starring this repository and sharing it with others!

---

## 🙏 Acknowledgements

This project is based on the amazing work by [burakorkmez/streamify-video-calls](https://github.com/burakorkmez/streamify-video-calls) and the [YouTube tutorial](https://www.youtube.com/watch?v=ZuwigEmwsTM).

[![Stars](https://img.shields.io/github/stars/burakorkmez/streamify-video-calls?style=social)](https://github.com/burakorkmez/streamify-video-calls)
[![YouTube Tutorial](https://img.shields.io/badge/YouTube-Tutorial-red?logo=youtube)](https://www.youtube.com/watch?v=ZuwigEmwsTM)

---

## 📄 License

Please refer to the original repository for license