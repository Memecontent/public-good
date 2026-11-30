> Historical planning document. For the current MVP and proposed Base creator pilot, read [BASE_PILOT.txt](BASE_PILOT.txt) and [the live demo](https://memecontent.fun/base/). Token, DAO, fundraising, staffing and older timeline statements below are historical concepts, not delivered features or verified grant evidence. Current contacts: [X](https://x.com/memecontent_fun), [Telegram](https://t.me/gipotezalabs), founder.memecontent.fun@gmail.com.

MemeContent – Technical Documentation:

<img src="assets/base.svg" alt="Base" width="32" height="32" />

Live MVP: https://memecontent.fun. Target ecosystem: Base Mainnet (chain ID 8453). Video generation runs offchain. The frontend now connects supported browser wallets and Coinbase Wallet on Base Mainnet and displays the connected address. Signed authentication is not implemented.

1. Introduction

MemeContent is a Web3-driven content generation platform built to empower memecoin projects on Base.
It provides automated tools for generating short-form ads (TikTok, Shorts, X, Instagram Reels), allowing crypto projects to produce creative content for community campaigns. Render time depends on the template and server load.
Create video ads for Base memecoins. TikTok, X, Shorts. Built to meme. Got ideas or suggestions? Let’s chat → hi@memecontent.com

2. Problem Statement

Sustaining Attention: Memecoin projects on Base need recurring creative content to support community engagement beyond their initial launch.
Lack of Marketing Tools: Teams have no resources for producing viral ads quickly.
Barriers for Non-Tech Founders: Many meme founders lack technical or design skills to create promotional content.
MemeContent solves these problems by providing automated, template-based video generation for memecoin promotion.

3. Technical Architecture
3.1 Backend

Language: Node.js (Express.js)

Core Service: FFmpeg video rendering engine wrapped in Node.js API
Database: MongoDB (storing users, templates, jobs)
Storage: Railway persistent volume for input and output video files in the current MVP; an optional S3-compatible storage adapter is also available
Queue System: In-process rendering queue with configurable concurrency; distributed workers are planned
Authentication: Base-compatible wallet connection is implemented in the frontend. A connected address is not a signed login; API requests are not wallet-authenticated.

3.2 Frontend

Framework:
React.js 18 + TypeScript
Vite
Lingui
Zod
Axios 
UI Design: Based on Figma → Responsive layout

Key Features:
Upload logo
Input text slogans
Select creative templates
Trigger video rendering
Download ZIP results

3.3 Rendering Engine

FFmpeg Integration:
Text overlays via drawtext
Logo insertion via overlay
Music mixing via amix

JSON Template Files:
Each video template comes with a JSON config:

{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Template 1",
  "logo": {
    "required": true,
    "baseSize": 200,
    "timestamps": [
      {
        "start": 5.54,
        "end": 6.54,
        "x": 20,
        "y": 25,
        "scale": 1.5
      },
      {
        "start": 6.54,
        "end": 7.54,
        "x": 30,
        "y": 1050,
        "scale": 1.0
      },
      {
        "start": 7.54,
        "end": 8.54,
        "x": 390,
        "y": 30,
        "scale": 1.5
      },
      {
        "start": 8.54,
        "end": 9.54,
        "x": 490,
        "y": 30,
        "scale": 1.0
      },
      {
        "start": 9.54,
        "end": 10.54,
        "x": 30,
        "y": 1050,
        "scale": 1.0
      },
      {
        "start": 10.54,
        "end": 11.54,
        "x": 30,
        "y": 30,
        "scale": 1.5
      },
      {
        "start": 11.54,
        "end": 12.54,
        "x": 390,
        "y": 30,
        "scale": 1.5
      },
      {
        "start": 12.54,
        "end": 13.54,
        "x": 290,
        "y": 850,
        "scale": 2.0
      }
    ]
  },
  "text": {
    "slots": [
      {
        "id": "title",
        "required": false,
        "timestamps": [
          { "start": 1, "end": 4, "x": 100, "y": 400 },
          { "start": 6, "end": 9, "x": 250, "y": 450 },
          { "start": 11, "end": 14, "x": 400, "y": 500 }
        ],
        "fontSize": 36,
        "fontColor": "white",
        "fontFile": null
      },
      {
        "id": "subtitle",
        "required": false,
        "timestamps": [
          { "start": 2, "end": 5, "x": 100, "y": 450 },
          { "start": 7, "end": 10, "x": 250, "y": 500 },
          { "start": 12, "end": 15, "x": 400, "y": 550 }
        ],
        "fontSize": 24,
        "fontColor": "#FFD700",
        "fontFile": null
      }
    ]
  }
}

3.4 Infrastructure

Hosting: Railway for the current grant demo, with MongoDB and a persistent media volume

Containerization: Docker + docker-compose for backend, frontend, FFmpeg, DB

CI/CD: GitHub Actions build and storage checks. Native Railway GitHub autodeploy requires repository access to be enabled

Scalability: One rendering service in the current MVP; distributed rendering workers are planned

4. Key Features

Template-Based Video Generation – Customize a video with a logo and slogans; render time depends on the source clip and server load.

Custom Templates – Logos + 2 slogan text fields + optional sound.

Multi-Platform Support – Formats optimized for TikTok, X, Shorts, Instagram.

Free-to-Use MVP – Lower entry barrier for memecoin founders.

Planned Email Notifications – Delivery links after rendering.

Future Utility Token (MCT) – Unlock premium templates, faster rendering.

5. Public Good for Base

Proposed impact: support Base community storytelling through reusable creative templates and creator participation. Measured adoption has not yet been established.

Supports ongoing campaigns for Base-based projects through reusable creative templates.

Lowers entry barrier for new founders → growth in number of launches on Base.

Planned impact measurements: completed videos, active creators, template usage and links to published campaigns about Base projects.

6. Roadmap (6 months)

Month 1–2: MVP launch (basic rendering, 5 templates, free use)

Month 3: Expand template library (20+ viral templates)

Month 4: Wallet integration + email notification system

Month 5: Advanced queue system for mass rendering (50–100 videos)

Month 6: Launch community competitions for designers to upload templates

7. Team

Founder, Digital Marketing Specialist (18 years, 500+ crypto blogger contacts, Web3 project launches)

Frontend Developer – React.js specialist

Backend Developer – Node.js + FFmpeg integration

Motion Designer – Viral crypto content production

DevOps – Infrastructure, CI/CD, scalability

8. Budget Use Case

Development: Backend, frontend, rendering engine

Design: Viral video templates (motion designers)

Infrastructure: Hosting, storage, CI/CD pipelines

Community: Hackathons, meme contests, marketing to attract users

9. Conclusion

MemeContent is a viral growth engine for Base memecoins.
By solving the short lifespan problem of meme tokens and providing instant marketing tools, the project drives adoption, increases visibility, and boosts the Base ecosystem worldwide.
