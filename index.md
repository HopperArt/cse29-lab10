<style>
  :root {
    --ink: #0f172a;
    --muted: #475569;
    --accent: #2563eb;
    --accent2: #db2777;
    --paper: #f8fafc;
    --card: #ffffff;
  }
  body {
    margin: 0;
    padding: 0;
    background:
      radial-gradient(circle at 10% 0%, #dbeafe 0, transparent 35%),
      radial-gradient(circle at 90% 10%, #fce7f3 0, transparent 30%),
      var(--paper);
    color: var(--ink);
    font-family: ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
    line-height: 1.65;
  }
  .page {
    max-width: 860px;
    margin: 0 auto;
    padding: 2.5rem 1.25rem 4rem;
  }
  .hero {
    position: relative;
    overflow: hidden;
    border-radius: 26px;
    padding: 2.2rem 1.8rem;
    color: white;
    background: linear-gradient(125deg, #0f172a, #1d4ed8 55%, #db2777);
    box-shadow: 0 18px 45px rgba(15, 23, 42, 0.25);
  }
  .hero::after {
    content: "";
    position: absolute;
    width: 220px;
    height: 220px;
    right: -70px;
    top: -100px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.16);
    animation: drift 7s ease-in-out infinite alternate;
  }
  @keyframes drift {
    from { transform: translate(0, 0) scale(1); }
    to   { transform: translate(-22px, 24px) scale(1.12); }
  }
  .hero h1 {
    margin: 0 0 0.4rem;
    font-size: clamp(2rem, 6vw, 3.2rem);
    letter-spacing: -0.03em;
    line-height: 1.05;
  }
  .hero p { margin: 0; max-width: 38rem; color: #e2e8f0; }
  .pill {
    display: inline-block;
    margin-bottom: 1rem;
    padding: 0.25rem 0.7rem;
    border: 1px solid rgba(255,255,255,0.4);
    border-radius: 999px;
    font-size: 0.78rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }
  .card {
    margin: 1.5rem 0;
    padding: 1.3rem 1.45rem;
    background: var(--card);
    border: 1px solid #e2e8f0;
    border-radius: 18px;
    box-shadow: 0 8px 24px rgba(15, 23, 42, 0.06);
  }
  h2 { margin-top: 2rem; letter-spacing: -0.02em; }
  a { color: var(--accent); }
  a:hover { color: var(--accent2); }
  code {
    padding: 0.1rem 0.35rem;
    border-radius: 6px;
    background: #e2e8f0;
    font-size: 0.9em;
  }
  pre {
    overflow-x: auto;
    padding: 1rem;
    border-radius: 12px;
    background: #0f172a;
    color: #e2e8f0;
  }
  pre code { background: transparent; padding: 0; color: inherit; }
  table { width: 100%; border-collapse: collapse; margin: 1rem 0; }
  th, td { padding: 0.55rem 0.7rem; border-bottom: 1px solid #e2e8f0; text-align: left; }
  th { background: #eff6ff; }
  blockquote {
    margin: 1rem 0;
    padding: 0.75rem 1rem;
    border-left: 4px solid var(--accent2);
    background: #fdf2f8;
    color: #831843;
    border-radius: 0 10px 10px 0;
  }
  .tag {
    display: inline-block;
    margin: 0.15rem;
    padding: 0.18rem 0.55rem;
    border-radius: 999px;
    background: #eff6ff;
    color: #1e40af;
    font-size: 0.85rem;
  }
  .flip {
    display: inline-block;
    padding: 0.8rem 1rem;
    border-radius: 14px;
    background: linear-gradient(135deg, #fef3c7, #fde68a);
    border: 1px solid #f59e0b;
    transition: transform 0.25s ease, box-shadow 0.25s ease;
  }
  .flip:hover {
    transform: translateY(-4px) rotate(-1.5deg);
    box-shadow: 0 12px 24px rgba(245, 158, 11, 0.25);
  }
  .button {
    appearance: none;
    border: 0;
    border-radius: 999px;
    padding: 0.7rem 1.1rem;
    background: #0f172a;
    color: white;
    font: inherit;
    cursor: pointer;
  }
  .button:hover { background: #1d4ed8; }
  .footer {
    margin-top: 3rem;
    color: var(--muted);
    font-size: 0.9rem;
    text-align: center;
  }
  @media (max-width: 560px) {
    .page { padding-top: 1.25rem; }
    .hero { padding: 1.6rem 1.25rem; border-radius: 20px; }
  }
</style>

<div class="page" markdown="1">

<div class="hero">
  <div class="pill">CSE 29 · Lab 10</div>
  <h1>HopperArt's corner<br>of the internet</h1>
  <p>A tiny GitHub Pages site about systems programming, tiny victories, and the things I like to make.</p>
</div>

![A colorful banner that says CSE 29 Lab 10](images/banner.svg)

## Hi, I'm HopperArt 👋

Welcome to my page! I'm a computer science student at **UC San Diego**, and this site is my
first hand-built corner of the web. I made it for **CSE 29: Systems Programming and Software
Tools**, where we have spent the quarter learning how programs actually work — from `fork()` and
`waitpid()` to pointers, memory, and HTTP servers.

I like the part of programming where a confusing pile of bytes suddenly becomes something that
works. This page is a small collection of that feeling.

> "The best way to learn a system is to build a tiny version of it."
>
> — something I now believe after writing a chat server

## A few things I have learned

| Topic | What stuck with me |
|---|---|
| Pointers | An address is just a number — but the type tells you *how* to read the bytes. |
| Processes | `fork()` gives you a copy-on-write twin; the parent and child then go their own ways. |
| HTTP | A request is text, a response is text, and the socket is the only magic part. |
| Debugging | A five-minute `printf` is sometimes worth an hour of guessing. |

Here is the smallest "hello" I can imagine in C:

```c
#include <stdio.h>

int main(void) {
    puts("hello, systems!");
    return 0;
}
```

## What I'm into

- **Tiny programming projects** — especially ones that make a visible result.
- 🎧 Music while debugging (lo-fi, jazz, or something with too many drums).
- 📚 Reading about how old computers and operating systems were built.
- 🌱 Long walks, good tea, and taking screenshots of pretty terminal themes.

I collected a few more favorites on my [hobbies page](hobbies.html).

## Links I actually use

- [CSE 29 course site](https://cse29.site/) — the course that produced this page.
- [GitHub Pages](https://pages.github.com/) — what makes this site possible.
- [Markdown cheat sheet](https://commonmark.org/help/) — I still check this.
- [My GitHub profile](https://github.com/HopperArt)

## A small interactive thing

I like little details. Hover over the card below, and press the button if you want a tiny
compliment:

<div class="card">
  <div class="flip">✨ hover me ✨</div>
  <p id="compliment">You are doing better than you think.</p>
  <button class="button" onclick="document.getElementById('compliment').textContent = compliments[Math.floor(Math.random() * compliments.length)];">Give me a compliment</button>
</div>

<script>
const compliments = [
  "Your pointers are probably pointing somewhere great.",
  "You remembered to free the memory. I'm proud of you.",
  "That bug is lucky to have you.",
  "You would make a very good scheduler.",
  "Your stack has good depth."
];
</script>

<details>
  <summary>Click for a CSE 29 joke</summary>
  <p>Why did the pointer go to therapy?</p>
  <p>It had too many dereferences.</p>
</details>

## Thanks for visiting

Made with Markdown, a little CSS, and a lot of <u>curiosity</u>. You can find the source in my
[GitHub repository](https://github.com/HopperArt/cse29-lab10).

<div class="footer">Last updated December 2026 · CSE 29 · UC San Diego</div>

</div>
