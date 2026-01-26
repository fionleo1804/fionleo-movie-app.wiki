This document outlines the technical decisions, architectural patterns, and assumptions made during the development of the **fionleo-movie-app**.

**The Vision: "Smooth & Simple**
My goal was to create a movie list that is completely seamless. I focused on speed, reliability, and fine details so the app feels invisible and stays out of your way.

**My Thought Process**
1. Why Next.js?

> Next.js is chosen because primarily because it was a key requirement of the assessment, but also because I understand the strategic value it brings to a modern web project.

> Next.js elevates the project's performance and optimization to a level where a developer can deliver a **production-ready** experience that is both fast and SEO-friendly. Most importantly, it allows for this without the overhead of manually configuring a complex build pipeline (like Webpack or Babel), letting me focus on building features rather than infrastructure.

2. Why Tailwind CSS?

> Tailwind is chosen to manage the "skin" and layout. It shifts the styling philosophy from writing custom CSS rules to a utility-first approach, which aligns perfectly with the goal of a "Smooth & Simple" experience.