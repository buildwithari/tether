# Tether

> Building a real-time collaborative code editor with Next.js, Monaco Editor, and Yjs

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

## What I'm Building

Tether is a real-time collaborative code editor that will allow multiple developers to write code together simultaneously. I'm building this as a learning project to explore operational transformation, CRDTs, and real-time synchronization technologies.

## Planned Features

### Core Features (In Progress)
- **Monaco Editor Integration** - Implementing a full-featured code editor with syntax highlighting
- **Real-time Collaboration** - Building support for multiple users to edit simultaneously with conflict-free merging
- **Live Cursors** - Working on showing where other developers are typing in real-time
- **User Presence** - Developing a view of all active users in the current session
- **Multi-language Support** - Adding support for JavaScript, TypeScript, Python, Java, C++, HTML, CSS, and more
- **Theme Switching** - Implementing light and dark themes
- **Persistent Sessions** - Building automatic saving and syncing across devices

### Technical Learning Goals
- Understanding Conflict-free Replicated Data Types (CRDTs) using Yjs
- Implementing WebSocket-based real-time communication
- Learning operational transformation for cursor synchronization
- Exploring binary encoding for efficient data transfer
- Working with PostgreSQL for persistent storage

## Tech Stack

### Frontend
- **Framework**: Next.js 14 (React 18)
- **Editor**: Monaco Editor (VS Code's editor engine)
- **Real-time Sync**: Yjs + y-monaco
- **Styling**: TailwindCSS
- **State Management**: React hooks

### Backend
- **Runtime**: Node.js
- **WebSocket Server**: ws + y-websocket
- **Database**: PostgreSQL
- **ORM**: Prisma (or raw SQL - still deciding)

### Infrastructure (Planned)
- **Frontend Hosting**: Vercel
- **Backend Hosting**: Railway / Render
- **Database Hosting**: Supabase / Railway

## Architecture (Proposed)

```
┌─────────────────┐         ┌──────────────────┐         ┌─────────────────┐
│   Client A      │         │  WebSocket       │         │   Client B      │
│  (Next.js)      │◄───────►│  Server          │◄───────►│  (Next.js)      │
│                 │         │  (Node.js)       │         │                 │
│  Monaco Editor  │         │                  │         │  Monaco Editor  │
│  + Yjs Binding  │         │  Yjs Provider    │         │  + Yjs Binding  │
└─────────────────┘         └──────────────────┘         └─────────────────┘
                                     │
                                     │
                                     ▼
                            ┌──────────────────┐
                            │   PostgreSQL     │
                            │   Database       │
                            │                  │
                            │  - Sessions      │
                            │  - Yjs Docs      │
                            └──────────────────┘
```

## Development Roadmap

### Milestone 1: Basic Code Editor (Week 1)
- [ ] Project setup
- [ ] Monaco Editor integration
- [ ] Language switching
- [ ] Theme switching
- [ ] Basic UI layout

### Milestone 2: Real-Time Sync (Week 2)
- [ ] Research CRDTs and Yjs
- [ ] WebSocket server setup
- [ ] Yjs-Monaco integration
- [ ] Database persistence
- [ ] Connection status indicator

### Milestone 3: Collaboration Features (Week 3)
- [ ] Multi-user cursor tracking
- [ ] User identity system
- [ ] Active users list
- [ ] Line number indicators

### Milestone 4: Polish & Deploy (Week 4)
- [ ] Session management (create/list/delete)
- [ ] Editable session names
- [ ] Share link functionality
- [ ] UI/UX polish
- [ ] Performance testing
- [ ] Deploy to production
- [ ] Demo video and documentation

## Project Goals

### What I'm Learning
1. **Real-time Systems**: Understanding how to build systems where multiple users interact simultaneously
2. **CRDTs**: Learning conflict-free data structures that enable true distributed collaboration
3. **WebSockets**: Implementing persistent bidirectional communication
4. **Editor Integration**: Working with complex third-party libraries like Monaco
5. **System Architecture**: Designing scalable client-server architecture
6. **Performance**: Optimizing for low-latency real-time interactions

### Why This Project
This project demonstrates skills relevant to building modern collaborative tools like Notion, Figma, or Google Docs. It tackles complex problems including:
- Real-time synchronization without conflicts
- Efficient data structures for collaboration
- Responsive UI with multiple simultaneous users
- Persistent state management

## Current Status

🚧 **In Development** - Currently working on Milestone 1

## Installation (Coming Soon)

Instructions for running locally will be added as development progresses.

## License

MIT License - see LICENSE file for details

## Acknowledgments

- Inspired by collaborative editors like VS Code Live Share, CodeSandbox, and Replit
- Built with the amazing Monaco Editor from Microsoft
- Real-time sync powered by Yjs

---

**Note**: This is an active learning project. Features and architecture may evolve as I learn more about real-time collaboration systems.